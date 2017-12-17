
import org.apache.tomcat.util.http.fileupload.IOUtils;

import javax.servlet.ServletOutputStream;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import javax.servlet.http.HttpSession;
import java.io.File;
import java.io.FileInputStream;
import java.io.IOException;


public class BaseController {

    public UserClient getClient(HttpServletRequest request){
        HttpSession session = request.getSession();
        return (UserClient) session.getAttribute(CONST.USER_CLIENT_KEY);
    }

    public void downLoad(HttpServletResponse response,String fileName,String filePath){
        response.setContentType("multipart/form-data");
        response.setHeader("Content-Disposition", "attachment;fileName=" + fileName);
        ServletOutputStream out;
        File file = new File(filePath);

        try {
            FileInputStream inputStream = new FileInputStream(file);
            out = response.getOutputStream();
            IOUtils.copy(inputStream, out);//使用commons-io组件进行文件流的处理

            IOUtils.closeQuietly(inputStream);
            out.close();

        } catch (IOException e) {
            e.printStackTrace();
        }
    }

}