### Http Request Get/Post
```java
package org.bearfly.tools;

import java.io.BufferedReader;
import java.io.InputStreamReader;
import java.io.PrintWriter;
import java.net.URL;
import java.net.URLConnection;
import java.util.List;
import java.util.Map;

import org.apache.log4j.LogManager;
import org.apache.log4j.Logger;


public class HttpRequest {
    public static final Logger log = LogManager.getLogger(HttpRequest.class);
    public static String sendGet(String urlstr, Map<String, String>...params) {
        String result = "";
        BufferedReader in = null;
        urlstr = urlstr + "?";
        try {
            for (Map<String, String> param : params) {
                for(String key : param.keySet()){
                    urlstr = urlstr + key +"="+ param.get("key");
                }
                
            }
            log.debug(urlstr);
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
        } catch (Exception e) {
            e.printStackTrace();
        }
        return result;
    }
    public static String sendPost(String urlstr, String param) {
        PrintWriter out = null;
        BufferedReader in = null;
        String result = "";
        try {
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
        } catch (Exception e) {
            e.printStackTrace();
        }
      
        return result;
    }    
    public static String formatOutput(String str, int len){
        if (str != null && str.length() < len){
            str = str + appendString("-", len - str.length());
        }
        return str +"->";
    }
    public static String appendString(String str, int factor){
        StringBuffer result = new StringBuffer("");
        for(int i = 0; i < factor; i++){
            result.append(str);
        }
        return result.toString();
    }
}

```
### Search string in Files/Directory
```Java
package org.bearfly.tools;

import java.io.BufferedReader;
import java.io.File;
import java.io.FileReader;
import java.io.IOException;

import org.apache.log4j.LogManager;
import org.apache.log4j.Logger;

public class FileUtils {
    private final static Logger log = LogManager.getLogger(FileUtils.class);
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
    public static void findText(String textSearched, String filePath) throws IOException{
        findText(textSearched, filePath, false);
    }
    public static void main(String[] args) {
        try {
            FileUtils.findText("org.bearfly.tools", "C:/Users/chenx/Desktop/GitSpace", false);
//            FileUtils.findText("PowerShell", "C:/Users/chenx/Desktop/aa");
        } catch (IOException e) {
            // TODO Auto-generated catch block
            e.printStackTrace();
        }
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
[https://github.com/bearfly1990/PowerScript/blob/master/Java/Scripts/DBCompare.md](https://github.com/bearfly1990/PowerScript/blob/master/Java/Scripts/DBCompare.md)
```Java
   /**
     * The main process method to compare two tables with several columns(default is all columns)
     * @param conn1
     * @param conn2
     * @param tableName
     * @param columns
     * @throws SQLException
     */
    public void compareTable(Connection conn1, Connection conn2, String tableName, String... columns) throws SQLException {

        ResultSet sourceResultSet;
        ResultSet targetResultSet;
        sourceResultSet = getResultSet(conn1, tableName, columns);
        targetResultSet = getResultSet(conn2, tableName, columns);

        Map<Long, String> sourceIdHash = new HashMap<Long, String>();
        Map<Long, String> targetIdHash = new HashMap<Long, String>();

        try {
            long rows = 0;
            do {
                // from source to target
                if (sourceResultSet.next()) {
                    if (targetResultSet.next()) {
                        // get the hash value for each record
                        long sourceHash = hash(getRowValues(sourceResultSet, sourceResultSet.getMetaData()));
                        long targetHash = hash(getRowValues(targetResultSet, targetResultSet.getMetaData()));
                        // put the hash as KEY and the id in the source table as VALUE
                        // if there is conflict, increase the hash value (I treat it have 11 conflict at most)
                        if (sourceIdHash.containsKey(sourceHash)) {
                            sourceIdHash.put(sourceHash + 1, sourceResultSet.getString(1));
                        } else {
                            sourceIdHash.put(sourceHash, sourceResultSet.getString(1));
                        }
                        if (targetIdHash.containsKey(targetHash)) {
                            targetIdHash.put(targetHash + 1, targetResultSet.getString(1));
                        } else {
                            targetIdHash.put(targetHash, targetResultSet.getString(1));
                        }
                        // remove the map if there is mapped hash code
                        // remove from the last conflict first, assume 11 at most.
                        // if the table are totally the same, the code below should work any time
                        if (targetIdHash.containsKey(sourceHash)) {
                            for (int i = 10; i >= 0; i--) {
                                if (targetIdHash.containsKey(sourceHash + i)) {
                                    targetIdHash.remove(sourceHash + i);
                                    break;
                                }
                            }
                            for (int i = 10; i >= 0; i--) {
                                if (sourceIdHash.containsKey(sourceHash + i)) {
                                    sourceIdHash.remove(sourceHash + i);
                                    break;
                                }
                            }
                        }
                        if (sourceIdHash.containsKey(targetHash)) {
                            for (int i = 10; i >= 0; i--) {
                                if (targetIdHash.containsKey(targetHash + i)) {
                                    targetIdHash.remove(targetHash + i);
                                    break;
                                }
                            }
                            for (int i = 10; i >= 0; i--) {
                                if (sourceIdHash.containsKey(targetHash + i)) {
                                    sourceIdHash.remove(targetHash + i);
                                    break;
                                }
                            }
                        }
                    } else {
                        // Add the source row
                        // if process go here, it means the target table record size is larger than source
                        long sourceHash = hash(getRowValues(sourceResultSet, sourceResultSet.getMetaData()));
                        if (sourceIdHash.containsKey(sourceHash)) {
                            sourceIdHash.put(sourceHash + 1, sourceResultSet.getString(1));
                        } else {
                            sourceIdHash.put(sourceHash, sourceResultSet.getString(1));
                        }
                    }
                } else {
                    if (targetResultSet.next()) {
                        // Add the target row
                        // if process go here, it means the target table record size is larger than source
                        long targetHash = hash(getRowValues(targetResultSet, targetResultSet.getMetaData()));
                        if (targetIdHash.containsKey(targetHash)) {
                            targetIdHash.put(targetHash + 1, targetResultSet.getString(1));
                        } else {
                            targetIdHash.put(targetHash, targetResultSet.getString(1));
                        }
                    } else {
                        break;
                    }
                }
                if (rows++ % 1000 == 0) {
                    System.out.println("Rows : " + rows);
                }
            } while (true);
        } finally {
            closeAll(sourceResultSet);
            closeAll(targetResultSet);
        }
        List<Long> repeatList = new ArrayList<Long>();
        //remove the same records from target hash map
        //also add the info to repeatList
        //print the unique record id in source table
        for (final Map.Entry<Long, String> mapEntry : sourceIdHash.entrySet()) {
            if (targetIdHash.containsKey(mapEntry.getKey())) {
                targetIdHash.remove(mapEntry.getKey());
                repeatList.add(mapEntry.getKey());
                continue;
            }
            System.out.println("Only in Source : " + mapEntry.getValue());
        }
        // print the unique record id in target table
        for (final Map.Entry<Long, String> mapEntry : targetIdHash.entrySet()) {
           /* if (sourceIdHash.containsKey(mapEntry.getKey())) {
                sourceIdHash.remove(mapEntry.getKey());
                continue;
            }*/
            System.out.println("Only in Target : " + mapEntry.getValue());
        }
        // remove the repeated record in the source table
        for(long idKey : repeatList){
            if(sourceIdHash.containsKey(idKey)){
                sourceIdHash.remove(idKey);
            }
        }
        System.out.println("In source and not target : " + sourceIdHash.size());
        System.out.println("In target and not source : " + targetIdHash.size());
    }
```