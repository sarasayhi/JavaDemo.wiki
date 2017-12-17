import org.springframework.core.io.DefaultResourceLoader;
import org.springframework.core.io.ResourceLoader;
import org.springframework.web.multipart.MultipartFile;
import org.springframework.web.multipart.MultipartHttpServletRequest;
import org.springframework.web.multipart.commons.CommonsMultipartResolver;

import javax.servlet.ServletContext;
import javax.servlet.http.HttpServletRequest;
import java.io.File;
import java.io.IOException;
import java.text.SimpleDateFormat;
import java.util.Iterator;

public class FileUpload {
    public static String upload(HttpServletRequest request) {

        ResourceLoader resourceLoader = new DefaultResourceLoader();
        String path = "";
        try {
            path = resourceLoader.getResource("file:").getFile().getAbsolutePath() + "/upload/";
        } catch (IOException e) {
            e.printStackTrace();
        }
        ServletContext t = request.getSession().getServletContext();
        CommonsMultipartResolver multipartResolver = new CommonsMultipartResolver(t);
        if (multipartResolver.isMultipart(request)) {
            MultipartHttpServletRequest multiRequest = (MultipartHttpServletRequest) request;
            Iterator iter = multiRequest.getFileNames();
            while (iter.hasNext()) {
                MultipartFile file = multiRequest.getFile(iter.next().toString());
                if (file != null) {
                    path += new SimpleDateFormat("yyyy_MM_dd_HH_mm_ss").format(System.currentTimeMillis()) + "_" + file.getOriginalFilename();
                    File tempFile = new File(path);
                    if (!tempFile.getParentFile().exists()) {
                        tempFile.getParentFile().mkdir();
                    }
                    if (!tempFile.exists()) {
                        try {
                            tempFile.createNewFile();
                        } catch (IOException e) {
                            e.printStackTrace();
                        }
                    }
                    try {
                        file.transferTo(tempFile);
                        System.out.println(tempFile.getAbsolutePath());
                    } catch (IllegalStateException e) {
                        e.printStackTrace();
                    } catch (IOException e) {
                        e.printStackTrace();
                    }
                }

            }
        }
        return path;
    }

}


import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.RequestMapping;

import javax.servlet.http.HttpServletRequest;

@Controller
public class UploadController {

    @RequestMapping ( "/" )
    public String sayHello() {
        return "hello";
    }

    @RequestMapping ( "upload" )
    public String upload(HttpServletRequest request) throws Exception {
        String path = FileUpload.upload(request);
        return "hello";
    }
}