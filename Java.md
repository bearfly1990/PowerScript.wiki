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