import java.io.BufferedInputStream;
import java.io.File;
import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.IOException;
import java.io.InputStream;
import java.io.OutputStream;
import java.io.UnsupportedEncodingException;
import java.util.Date;
import java.util.HashMap;
import java.util.Map;
import java.util.Properties;
import java.util.UUID;
import org.apache.commons.lang.time.DateFormatUtils;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.util.FileCopyUtils;


/**
 * 文件处理工具类
 */
public class FileTool {

	private static Logger log = LoggerFactory.getLogger(FileTool.class); 

	/**
	 * 上传文件
	 * @param bytes 文件流
	 * @param originalFilename 文件名
	 * @param realPath 上传的路径
	 * @param contextPath 本地服务器相对路径
	 * @return
	 * @throws IOException 
	 */
	public static Map<String, Object> uploadFile(byte[] bytes, String originalFilename, String realPath, String contextPath){
    	Map<String,Object> result = new HashMap<String, Object>();
    	try{
    		String currentDate = DateFormatUtils.format(new Date(), "yyyyMMdd");
    		StringBuffer path = new StringBuffer();
    		StringBuffer urlPath = new StringBuffer();
    		String uuid = UUID.randomUUID().toString().replace("-", "");
    		path.append(realPath).append(File.separator).append(currentDate).append(File.separator)
    		.append(uuid).append(File.separator).append(originalFilename);
    	 	File imageFile = new File(path.toString());
     		if (!imageFile.getParentFile().exists()){
     			imageFile.getParentFile().mkdirs();
    		}
 	        FileCopyUtils.copy(bytes, imageFile);
     		urlPath.append(contextPath).append(File.separatorChar).append(currentDate).append(File.separatorChar)
    		.append(uuid).append(File.separatorChar).append(originalFilename);
     		result.put("ctxPath", path.toString());
			result.put("urlPath", urlPath.toString());
     		result.put("fileId", uuid);
    	}catch(Exception e){
    		log.error("上传图片出错",e);
    	}
		return result;
    }
	/** 
     * 根据KEY，读取文件对应的值 
     * @param fileName 文件名
     * @param key 键 
     * @return key对应的值 
     */  
    public static String readData(String fileName, String key) {  
        //获取绝对路径  
        String filePath = FileTool.class.getClassLoader().getResource("").getPath()+fileName;
        try {
			filePath = java.net.URLDecoder.decode(filePath,"utf-8");
		} catch (UnsupportedEncodingException e1) {
			e1.printStackTrace();
		}
        Properties props = new Properties();  
        try {  
            InputStream in = new BufferedInputStream(new FileInputStream(filePath));  
            props.load(in);  
            in.close();  
            String value = props.getProperty(key);  
            return value;  
        } catch (Exception e) {  
            e.printStackTrace();  
            return null;  
        }  
    }  
    /** 
     * 修改或添加键值对 如果key存在，修改, 反之，添加。 
     * @param fileName 文件名
     * @param key 键 
     * @param value 键对应的值 
     */  
    public static void writeData(String fileName, String key, String value) {  
        //获取绝对路径  
        String filePath = FileTool.class.getClassLoader().getResource("").getPath()+fileName;
        try {
			filePath = java.net.URLDecoder.decode(filePath,"utf-8");
		} catch (UnsupportedEncodingException e1) {
			e1.printStackTrace();
		}
        Properties prop = new Properties();  
        try {  
            File file = new File(filePath);  
            if (!file.exists())  
                file.createNewFile();  
            InputStream fis = new FileInputStream(file);  
            prop.load(fis);  
            //一定要在修改值之前关闭fis  
            fis.close();  
            OutputStream fos = new FileOutputStream(filePath);  
            prop.setProperty(key, value);  
            //保存，并加入注释  
            prop.store(fos, "Update '" + key + "' value");  
            fos.close();  
        } catch (IOException e) {  
            System.err.println("Visit " + filePath + " for updating " + value + " value error");  
        }  
    }  
}