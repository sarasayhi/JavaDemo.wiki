import org.apache.tomcat.util.http.fileupload.IOUtils;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestMethod;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.ResponseBody;

import javax.servlet.ServletOutputStream;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import java.io.File;
import java.io.FileFilter;
import java.io.FileInputStream;
import java.io.IOException;
import java.nio.file.Files;
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;
import java.util.*;

@Controller
public class IndexController extends BaseController{

    private final static Logger logger = LoggerFactory.getLogger(IndexController.class);

    @Autowired
    private DevelopTaskService developTaskService;

    @Value("${oreo.exportPath}")
    private String exportPath;

    @RequestMapping(value = "index", method = RequestMethod.GET)
    public String index(HttpServletRequest request, HttpServletResponse response,Model model){
        File dir = new File(exportPath);
        List<Map<String,String>> list = new ArrayList<>();
        if (dir.exists()){
            File[] files = dir.listFiles(pathname -> pathname.getName().endsWith(".xlsx"));
            Map<String,String> map = null;
            for (File file : files) {
                map = new HashMap<>();
                map.put("fileName",file.getName());
                map.put("exportTime", DateUtils.format(file.lastModified(),CONST.DATE_TIME_FORMAT));
                list.add(map);
            }
        }
        list.sort((o1, o2) -> o2.get("exportTime").compareTo(o1.get("exportTime")));
        model.addAttribute("list",list);
        return "index";
    }

    @RequestMapping(value = "export",method = RequestMethod.POST)
    @ResponseBody
    public void export(HttpServletRequest request, HttpServletResponse response, String startDate, String endDate){
        String filePath = developTaskService.export(getClient(request), LocalDate.parse(startDate, DateTimeFormatter.ofPattern(CONST.DATE_FORMAT)),
                LocalDate.parse(endDate, DateTimeFormatter.ofPattern(CONST.DATE_FORMAT)));
        logger.info(filePath);
        String fileName = getFileName(filePath);
        downLoad(response,fileName,filePath);
    }

    private String getFileName(String filePath) {
        int pos = filePath.lastIndexOf(File.separator);
        if (pos == -1){
            return "export.xlsx";
        }
        return filePath.substring(pos);
    }



    @RequestMapping(value = "download",method = RequestMethod.POST)
    @ResponseBody
    public void download(HttpServletRequest request, HttpServletResponse response, String fileName){
        downLoad(response,fileName,exportPath + File.separator + fileName);
    }

}