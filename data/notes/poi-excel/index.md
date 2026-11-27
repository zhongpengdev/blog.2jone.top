---
title: POI库操作Excel
date: 2026-11-27
slug: "poi-excel"
---

# 核心对象与选型

- `XSSFWorkbook`：创建 `.xlsx` 工作簿（适合小表格；几万行大数据量用 `SXSSFWorkbook`，否则容易 OOM）
- `XSSFSheet`：创建工作表
- `XSSFRow`：创建行（表头行 `createRow(0)`，数据行从 `r + 1` 开始）
- `createCell(i).setCellValue(...)`：写入单元格
- `ByteArrayOutputStream` + `ByteArrayInputStream`：先写进内存字节数组，再通过 `SDK.getDCAPI().write(...)` 上传到平台 DC 仓库生成下载链接

# 完整代码与注释

```java
/**
 * SXSSFWorkbook适合数据量大的情况下的操作（几万行）
 *
 * 如果是小的表格可以用XSSFWorkbook，数据大的时候OOM
 *
 * XSSFWorkbook workbook = new XSSFWorkbook();
 * XSSFSheet sheet = workbook.createSheet("差旅报销");
 * XSSFRow headRow = sheet.createRow(0);          // 创建表头行
 *
 * headRow.createCell(0).setCellValue("单号");    // 第1列
 * headRow.createCell(1).setCellValue("申请人");  // 第2列
 * headRow.createCell(2).setCellValue("金额");    // 第3列
 * // ... 之后再用 sheet.createRow(1)、createRow(2) 逐行写数据
 *
 * @param us
 * @param rowsJson
 * @return
 * @throws Exception
 */
@Mapping("com.awspaas.user.apps.cwfk.travel.history.export")
public String exportExcel(UserContext us, @Param("rowsJson") String rowsJson) throws Exception {

    if (rowsJson == null || rowsJson.trim().isEmpty()) {
        return ResponseObject.newWarnResponse().put("msg", "没有可导出的数据！").toString();
    }

    // 将json字符串解析成JSON Array对象
    JSONArray list = JSON.parseArray(rowsJson);

    if (list == null || list.isEmpty()) {
        return ResponseObject.newWarnResponse().put("msg", "没有可导出的数据！").toString();
    }

    // Apache POI API 专门读取office文件的
    /**
     * 使用 XSSFWorkbook创建.xlsx工作簿
     *
     * XSSFSheet创建工作表
     */
    XSSFWorkbook workbook = new XSSFWorkbook();
    XSSFSheet sheet = workbook.createSheet("历史出差记录");

    // 写表头
    String[] headers = {"用户名称", "部门名称", "出差省", "出差市", "出差时间从", "出差时间到", "交通工具", "出发机场"};
    String[] fields = {"TRUSERNAME", "TRDEPTNAME", "TRNUMBER1", "TRREASON", "TRSTARTDATE", "TRENDDATE", "TRJTGJ", "TRSTARTAIR"};

    // 创建第一行
    XSSFRow headRow = sheet.createRow(0);

    // 创建表头，写入headers到.xlsx
    for (int i = 0; i < headers.length; i++) {
        headRow.createCell(i).setCellValue(headers[i]);
    }

    // 写入数据行
    for (int r = 0; r < list.size(); r++) {

        // 取出rowsJSON的每一行
        JSONObject item = list.getJSONObject(r);
        XSSFRow dataRow = sheet.createRow(r + 1); // 从表头下一行开始，创建每一行

        // 给每一行数据赋值 -> dataRow.createCell(c).setValue();
        // 每一行的每一列
        for (int c = 0; c < fields.length; c++) {

            String val = item.getString(fields[c]);

            // 导出的时候不需要映射交通工具的字典，直接输出就行，因为是拿的前端的rowsJSON
            dataRow.createCell(c).setCellValue(val == null ? "" : val);
        }
    }

    /**
     * 写入内存流并上传到平台 DC 仓库生成下载链接
     *
     * ByteArrayOutputStream 内存Byte[]数组
     *
     * FileOutputStream是直接写到硬盘上
     *
     * 将workbook Excel二进制写到out里面 -> workbook.write(out)
     *
     * 创建DCContext
     *
     * SDK.getDCAPI().write() 将数据写到Contet里面
     *
     */
    ByteArrayOutputStream out = new ByteArrayOutputStream();
    workbook.write(out); // 要求传一个输出流，因为要往出写东西，直接写到out里面
    workbook.close();

    String fileName = "历史出差记录_" + System.currentTimeMillis() + ".xlsx";

    DCContext dcContext = new DCContext(
            us,
            SDK.getDCAPI().getDCProfile(APP_ID, "cwfk-export"), // APPID的cwfk-export仓库，专门用来存导出.xslx 生成下载链接
            APP_ID,
            "export_tmp",
            "TRAVEL_EXPORT",
            fileName
    );

    // .write(new ByteArrayInputStream(out.toByteArray()), dcContext);
    // 从字节数组中读取文件数据，存储至DC
    // boolean write(java.io.InputStream data,
    //              DCContext context) 第一个参数需要一个输入流InputStream来读取数据
    // out.toByteArray() -> 将输出流变成了一个 Byte[]数组
    boolean writeOk = SDK.getDCAPI().write(new ByteArrayInputStream(out.toByteArray()), dcContext);

    String downloadUrl = dcContext.getDownloadURL();

    System.out.println("[导出Excel] writeOk=" + writeOk + ", existFile=" + dcContext.existFile() + ", url=" + downloadUrl);

    return ResponseObject.newOkResponse()
            .put("fileUrl", downloadUrl)
            .put("fileName", fileName)
            .toString();
}
```
