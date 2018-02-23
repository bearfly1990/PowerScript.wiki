### Http Request Get/Post
[HttpRequest.java](https://github.com/bearfly1990/PowerScript/blob/master/Java/Scripts/HttpRequest.java)
```java
// Get Request
URL url = new URL(urlstr);
URLConnection conn = url.openConnection();
conn.setRequestProperty("accept", "*/*");
conn.setRequestProperty("connection", "Keep-Alive");
conn.setRequestProperty("user-agent","JavaSE1.8/Eclipse");
conn.connect();
Map<String, List<String>> map = conn.getHeaderFields();
for (String key : map.keySet()) {
    log.info(formatOutput(key, 30) + map.get(key));
}
in = new BufferedReader(new InputStreamReader(conn.getInputStream()));
String line;
while ((line = in.readLine()) != null) {
    result += line;
}
in.close();
```
```Java

//Post Request
URL realUrl = new URL(urlstr);
URLConnection conn = realUrl.openConnection();
conn.setRequestProperty("accept", "*/*");
conn.setRequestProperty("connection", "Keep-Alive");
conn.setRequestProperty("user-agent","JavaSE1.8/Eclipse");
conn.setDoOutput(true);
conn.setDoInput(true);
out = new PrintWriter(conn.getOutputStream());
out.print(param);
out.flush();
in = new BufferedReader(new InputStreamReader(conn.getInputStream()));
String line;
while ((line = in.readLine()) != null) {
    result += line;
}
out.close();
in.close();

```
### Search string in Files/Directory
[FileUtils.java](https://github.com/bearfly1990/PowerScript/blob/master/Java/Scripts/FileUtils.java)
```Java
FileUtils.findText("org.bearfly.tools", "C:/Users/chenx/Desktop/GitSpace", false);
```
```Java
public static void findText(String textSearched, String filePath, Boolean caseSensitive) throws IOException{
    File root   = new File(filePath);
    if (root.isDirectory()) {
        File[] leaves = root.listFiles();
        for(int i = 0; i < leaves.length;i++){
            findText(textSearched, leaves[i].getAbsolutePath(), caseSensitive);
        }
    }else{
        BufferedReader br   = new BufferedReader(new FileReader(root));
        StringBuffer sb     = new StringBuffer("");
        String lineText     = br.readLine();
        while(!(lineText == null)){
            sb.append(lineText);
            lineText        = br.readLine();
        }
        if (caseSensitive){
            if (sb.toString().contains(textSearched)){
                log.info(root.getAbsolutePath());
            }
        }else{ 
            if (sb.toString().toLowerCase().contains(textSearched.toLowerCase())){
                log.info(root.getAbsolutePath());
            }
        }
        br.close();
    }
}
```
### Encode/Decode File
```Java
    public static void EncodeFile(String src, String target, final int key) throws IOException{
        File srcFile = new File(src);
        File tgtFile = new File(target);
        if(!srcFile.exists()){
            log.error("Source File Not Exist");
        }else{
            if(!tgtFile.exists()){
                log.info("Target File Not Exist, Is Created Now");
                tgtFile.createNewFile();
            }
            InputStream fis = new FileInputStream(srcFile);
            OutputStream fos = new FileOutputStream(target);
            int dataOfFile;
            while ((dataOfFile = fis.read()) > -1) {
                fos.write(dataOfFile^key);
            }
            fis.close();
            fos.flush();
            fos.close();
        }
    }
    public static void DecodeFile(String src, String target, final int key) throws IOException{
        File srcFile = new File(src);
        File tgtFile = new File(target);
        if(!srcFile.exists()){
            log.error("Encoded File Not Exist");
        }else{
            if(!tgtFile.exists()){
                log.info("Target Decoded File Not Exist, Is Created Now");
                tgtFile.createNewFile();
            }
            InputStream fis = new FileInputStream(srcFile);
            OutputStream fos = new FileOutputStream(target);
            int dataOfFile;
            while ((dataOfFile = fis.read()) > -1) {
                fos.write(dataOfFile^key);
            }
            fis.close();
            fos.flush();
            fos.close();
        }
    }
```
### Compare Tables in different DB
[DBCompare.md](https://github.com/bearfly1990/PowerScript/blob/master/Java/Scripts/DBCompare.md)
The Core solution is using the hash to identify the record is matched or not.
```Java
private Object[] getRowValues(final ResultSet resultSet, final ResultSetMetaData resultSetMetaData)
        throws SQLException {
    List<Object> rowValues = new ArrayList<Object>();
    // i = 1 is the column 'id'
    for (int i = 2; i < resultSetMetaData.getColumnCount(); i++) {
        rowValues.add(resultSet.getObject(i));
    }
    return rowValues.toArray(new Object[rowValues.size()]);
}

private final Long hash(final Object... objects) {
    StringBuilder builder = new StringBuilder();
    for (Object object : objects) {
        builder.append(object);
    }
    return hash(builder.toString());
}

public Long hash(final String string) {
    // Must be prime of course
    long seed = 131; // 31 131 1313 13131 131313 etc..
    long hash = 0;
    char[] chars = string.toCharArray();
    for (int i = 0; i < chars.length; i++) {
        hash = (hash * seed) + chars[i];
    }
    return Long.valueOf(Math.abs(hash));
}    
```