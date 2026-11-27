---
title: POI库操作Docx
date: 2026-11-27
slug: "poi-docx"
---

# 文档层级结构

```text
XWPFDocument
└── XWPFTable
    └── XWPFTableRow
        └── XWPFTableCell        ← 注意：Cell 实现了 IBody
            ├── XWPFParagraph    ← 单元格里的段落
            │   └── XWPFRun      ← 真正的文字/图片
            └── XWPFTable        ← 单元格里还能嵌套表格（递归）
```

`document -> table -> row -> cell -> p -> run`（`Picture` 也包含在 `run` 里面）

# 完整代码与注释

```java
/**
 * 将用户的当前的bindId的流程清单信息打印出来到docx
 *
 * XWPFDocument
 * └── XWPFTable
 *     └── XWPFTableRow
 *         └── XWPFTableCell        ← 注意：Cell 实现了 IBody
 *             ├── XWPFParagraph    ← 单元格里的段落
 *             │   └── XWPFRun      ← 真正的文字/图片
 *             └── XWPFTable        ← 单元格里还能嵌套表格（递归）
 *
 * document -> table -> row -> cell -> p -> run(具体的文本块， Picture也包含在run里面)
 *
 * table下面的row是每一行
 *
 * cell是每一个单元格
 *
 * cell下面定位 Paragraoh：
 * ┌──────────────────────────┐
 * │ 姓名：张三                │   ← 第 1 段，其中「姓名」加粗
 * │ 年龄：20                 │   ← 第 2 段（回车换行）
 * └──────────────────────────┘
 *
 *再从p下面拿run,去run里面判断。
 *
 *-----------------------------
 *
 * import org.apache.poi.xwpf.usermodel.*;
 * import java.io.FileOutputStream;
 *
 * // 1. 新建空白文档
 * XWPFDocument document = new XWPFDocument();
 *
 * // 2. 创建段落
 * XWPFParagraph paragraph = document.createParagraph();
 * paragraph.setAlignment(ParagraphAlignment.CENTER); // 居中对齐
 *
 * // 3. 在段落里创建 Run，写入文字并设样式
 * XWPFRun run = paragraph.createRun();
 * run.setText("差旅报销单");
 * run.setBold(true);
 * run.setFontSize(18);
 * run.setFontFamily("宋体"); // 处理中文时建议显式设置字体
 *
 * // 4. 需要表格就用 createTable
 * XWPFTable table = document.createTable(2, 3); // 2行3列
 * table.getRow(0).getCell(0).setText("姓名");
 * table.getRow(0).getCell(1).setText("金额");
 * // ... 继续填充其他单元格
 *
 * @param us
 * @param bindId
 * @return
 * @throws Exception
 */
@Mapping("com.awspaas.user.apps.cwfk.travel.exportDocx")
public String exportDocx(UserContext us, @Param("bindId") String bindId) throws Exception {

    /**
     *
     * .query()先选中某张表 返回的是一个BOQueryAPI（查询条件构造器）
     *
     * .detailByBindId(bindId) 查询唯一的一条主表记录
     *
     * 封装成BO对象并返回
     */
    BO mainBo = SDK.getBOAPI().query("BO_EU_ACT_TRAVEL_P").detailByBindId(bindId);

    if (mainBo == null) {
        return ResponseObject.newWarnResponse().put("msg", "未找到单据数据！").toString();
    }

    /**
     * 子表可能有多行，所以需要 .bindId(bindId).list -> List<BO>
     */
    List<BO> subList = SDK.getBOAPI().query("BO_EU_ACT_TRAVEL_S1").bindId(bindId).list();

    // 创建空白新文档 -> new XWPFdocument()
    String appPath = SDK.getAppAPI().getAppContext(APP_ID).getPath();

    // 通过 getProperity() 拿后半段的地址
    String lastPath = SDK.getAppAPI().getProperty("com.awspaas.user.apps.cwfk", "docx_print_template_path");

    XWPFDocument doc = new XWPFDocument(new FileInputStream(appPath + lastPath)); //通过appPath拿到模板docx

    /**
     * 光放进 textMap 不会自动替换，真正执行替换的是下面调用的 replaceAndSign(...)
     *
     *         // 占位符映射规则 -> 一个HashMap<String, String>
     *
     *         // 生成一个Map
     */
    Map<String, String> textMap = new HashMap<>();
    textMap.put("${TRUSERNAME}", mainBo.getString("TRUSERNAME"));
    textMap.put("${TRDEPTNAME}", mainBo.getString("TRDEPTNAME"));
    textMap.put("${TRDATE1}", mainBo.getString("TRDATE1"));
    textMap.put("${TRNUMBER1}", mainBo.getString("TRNUMBER1"));
    textMap.put("${TRREASON}", mainBo.getString("TRREASON"));

    // 备注 是可选字段，需要先判断是不是空，友好提示
    String remark = mainBo.getString("TRREMARK");
    textMap.put("${TRREMARK}", (remark == null || remark.trim().isEmpty()) ? "无" : remark);

    // ------------------------------
    // 将明细动态填到明细表
    // 填充出差明细表

    /**
     * doc.getTables().size() > 1 的意思是：判断这个 Word 模板里是不是至少有 2 张表格。
     *
     * doc.getTables() 会把 Word 文档里的所有表格拿出来：
     *
     * 第 1 张表（索引 0）：上面的主表
     *
     * 第 2 张表（索引 1）：下面的出差明细表
     *
     * 加这个判断是为了防报错：确保下面执行 doc.getTables().get(1) 去拿第 2 张表时，不会因为模板里没有第 2 张表而报下标越界异常。
     */
    if (doc.getTables().size() > 1 && subList != null) {

        XWPFTable subTable = doc.getTables().get(1); // 明细表表格
        String[] subFields = {"TRUSERNAME", "TRDEPTNAME", "TRNUMBER1", "TRREASON", "TRSTARTDATE", "TRENDDATE", "TRJTGJ", "TRSTARTAIR"};

        for (BO subBo : subList) { // 每一条BO
            // 在子表的表头下面新加一行（写BO数据）
            XWPFTableRow newRow = subTable.createRow();

            for (int i = 0; i < subFields.length; i++) {

                String val = subBo.getString(subFields[i]); // 字段对应的真实值

                // 如果是TRUSERNAME字段 -> 转成真实名称
                if ("TRUSERNAME".equals(subFields[i]) && val != null && !val.isEmpty()) {
                    String realName = SDK.getORGAPI().getUserNames(val);
                    if (realName != null && !realName.isEmpty()) {
                        val = realName;
                    }
                }

                // 如果是TRJTGJ字段的话，需要实现交通工具映射
                if ("TRJTGJ".equals(subFields[i]) && val != null) {
                    val = SDK.getDictAPI().getValue(APP_ID, "cxgj", val);
                }

                // 新增的那一行，的每一个 cell 设置值 val
                newRow.getCell(i).setText(val == null ? "" : val);
            }
        }
    }

    // -----------------------------------
    /**
     * File对象，拿到文件的路径句柄
     *
     * 遍历段落与表格，替换文字并在 ${SIGN_IMG} 处插入电子签章图片
     */

    String templateApprovedPNGPath = SDK.getAppAPI().getProperty("com.awspaas.user.apps.cwfk", "docx_print_template_approved_png_path");
    File stampFile = new File(appPath + templateApprovedPNGPath);

    // 扫描表格里面
    for (XWPFTable table : doc.getTables()) { // 所有的表格
        for (XWPFTableRow row : table.getRows()) { // 表格每一行
            for (XWPFTableCell cell : row.getTableCells()) { // 每一个格子
                replaceAndSign(cell.getParagraphs(), textMap, stampFile); // cell的每一个段落
            }
        }
    }

    // 内存输出缓存流
    ByteArrayOutputStream out = new ByteArrayOutputStream();
    doc.write(out);
    doc.close();

    String fileName = "出差审批单_" + mainBo.getString("TRUSERNAME") + ".docx";

    DCContext dcContext = new DCContext(
            us,
            SDK.getDCAPI().getDCProfile(APP_ID, "cwfk-export"),
            APP_ID,
            "export_tmp", // 一级目录名
            "DOCX_EXPORT", // 二级目录名
            fileName
    );

    SDK.getDCAPI().write(new ByteArrayInputStream(out.toByteArray()), dcContext);

    return ResponseObject.newOkResponse()
            .put("fileUrl", dcContext.getDownloadURL())
            .put("fileName", fileName)
            .toString();
}
```
