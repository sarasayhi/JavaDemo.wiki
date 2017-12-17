@Service
public class DevelopTaskService {

    private final static Logger logger = LoggerFactory.getLogger(DevelopTaskService.class);

    @Value("${oreo.exportPath}")
    private String exportPath;
    @Autowired
    private LoginService loginService;
    @Autowired
    private DevelopTaskRepository developTaskRepository;

    @Autowired
    private PendingDevelopTaskRepository pendingDevelopTaskRepository;

    @Autowired
    private RemarkRepository remarkRepository;
    @Value("${oreo.oau}")
    private String oau;

    @Value("${oreo.oap}")
    private String oap;
    private Map<String, PendingDevelopTaskDomain> toPendingMap(List<PendingDevelopTaskDomain> list) {
        Map<String, PendingDevelopTaskDomain> map = new HashMap<>();
        list.forEach(model -> map.put(model.getDevelopTaskId(), model));
        return map;
    }

    private Map<String, DevelopTaskDomain> toMap(List<DevelopTaskDomain> list) {
        Map<String, DevelopTaskDomain> map = new HashMap<>();
        list.forEach(model -> map.put(model.getDevelopTaskId(), model));
        return map;
    }

    public List<PendingDevelopTaskDomain> queryPending(UserClient client, int start) {
        return client.getHandler().queryPending(start);
    }

    /**
     * LocalDate endDate = LocalDate.now();
     * LocalDate startDate = endDate.minusYears(1);
     *
     * @param startDate
     * @param endDate
     * @return
     */
    public String export(UserClient client, LocalDate startDate, LocalDate endDate) {
        UserClient clientex = loginService.login(oau, oap);
        String filePath = client.getHandler().developTaskExport(startDate, endDate, exportPath);
        try {
            List<DevelopTaskDomain> list = readHtml(filePath);
            List<PendingDevelopTaskDomain> result = pendingDevelopTaskRepository.findAll();
            Map<String, PendingDevelopTaskDomain> map = toPendingMap(result);

            List<DevelopTaskDomain> notFound = new ArrayList<>();

            List<RemarkDomain> remarks = remarkRepository.findAll();

            Map<String,RemarkDomain> rdMap = remarks.stream().collect(Collectors.toMap(RemarkDomain::getDevelopTaskId,domain -> domain));

            list.forEach(model -> {
                PendingDevelopTaskDomain m = map.get(model.getDevelopTaskId());
                if (m != null) {
                    model.ext(m);
                } else {
                    notFound.add(model);
                }
                RemarkDomain rd = rdMap.get(model.getDevelopTaskId());
                if (rd != null){
                    model.setRemark2(rd.getRemark());
                    model.setType(rd.getType());
                    model.setUrgent(rd.getUrgent());
                }
            });

            refresh(client, notFound, 1);

            String savePath = exportPath + File.separator + startDate.format(DateTimeFormatter.ofPattern(CONST.DATE_SIMPLE_FORMAT)) + "-"
                    + endDate.format(DateTimeFormatter.ofPattern(CONST.DATE_SIMPLE_FORMAT)) + ".xlsx";

            list.sort((o1, o2) -> o2.getDevelopTaskId().compareTo(o1.getDevelopTaskId()));

            List<String> developTaskIds = new ArrayList<>();
            list.forEach(domain -> developTaskIds.add(domain.getDevelopTaskId()));
            if (developTaskIds.size() != 0) {
                developTaskRepository.deleteByDevelopTaskIdIn(developTaskIds);
                developTaskRepository.flush();
            }
            developTaskRepository.save(list);

            writeXlsx(list, savePath);

            return savePath;
        } catch (IOException e) {
            e.printStackTrace();
        }

        return null;
    }

    /**
     * 写Excel
     *
     * @param list
     */
    private void writeXlsx(List<DevelopTaskDomain> list, String savePath) throws IOException {
        InputStream in = this.getClass().getResourceAsStream("/template.xlsx");
        XSSFWorkbook wb = new XSSFWorkbook(in);
        XSSFSheet sheet = wb.getSheetAt(0);

        CreationHelper createHelper = wb.getCreationHelper();
        CellStyle hlink_style = wb.createCellStyle();
        Font hlink_font = wb.createFont();
        hlink_font.setUnderline(Font.U_SINGLE);
        hlink_font.setColor(IndexedColors.BLUE.getIndex());
        hlink_style.setFont(hlink_font);

        DevelopTaskDomain model = null;
        for (int i = 0; i < list.size(); i++) {
            model = list.get(i);
            XSSFRow row = sheet.createRow(i + 1);
            XSSFCell cell = row.createCell(0);
            cell.setCellValue(model.getDevelopTaskId());
            XSSFHyperlink link = (XSSFHyperlink)createHelper
                    .createHyperlink(Hyperlink.LINK_URL);
            link.setAddress(RequestHandler.HOST + model.getHref());
            cell.setHyperlink(link);
            cell.setCellStyle(hlink_style);
            row.createCell(1).setCellValue(model.getMonitorId());
            row.createCell(2).setCellValue(model.getName());
            row.createCell(3).setCellValue(model.getArea());
            row.createCell(4).setCellValue(model.getCompany());
            row.createCell(5).setCellValue(model.getUser());
            row.createCell(6).setCellValue(model.getStatus());
//            row.createCell(7).setCellValue(model.getStartTime());
            row.createCell(7).setCellValue(model.getDispatchUser());
            row.createCell(8).setCellValue(model.getWorkload());
            row.createCell(9).setCellValue(model.getRelateteam());
            row.createCell(10).setCellValue(model.getVersion());
//            row.createCell(12).setCellValue(model.getTransDepartment());
            row.createCell(11).setCellValue(model.getRemark());
            row.createCell(12).setCellValue(model.getDemand());
        }

        FileOutputStream out = new FileOutputStream(savePath);
        wb.write(out);
        out.close();
    }

    private void refresh(UserClient client, List<DevelopTaskDomain> notFound, int start) {
        if (notFound.size() > 0) {
            Map<String, DevelopTaskDomain> map = toMap(notFound);
            List<PendingDevelopTaskDomain> save = new ArrayList<>();
            List<PendingDevelopTaskDomain> list = queryPending(client, start);
            list.forEach(model -> {
                DevelopTaskDomain dModel = map.get(model.getDevelopTaskId());
                if (dModel != null) {
                    dModel.ext(model);
                    save.add(model);
                    notFound.remove(dModel);
                }
            });
            pendingDevelopTaskRepository.save(save);
            refresh(client, notFound, start + list.size());
        }
    }

    private List<DevelopTaskDomain> readHtml(String path) throws IOException {
        Document doc = Jsoup.parse(new File(path), "gb2312");
        Elements tables = doc.getElementsByTag("table");
        Elements trs = tables.first().getElementsByTag("tr");
        List<DevelopTaskDomain> list = new ArrayList<>();
        for (int i = 2; i < trs.size(); i++) {
            Element tr = trs.get(i);
            Elements tds = tr.getElementsByTag("td");
            DevelopTaskDomain domain = new DevelopTaskDomain();
            domain.setDevelopTaskId(getValue(tds, 0));
            domain.setMonitorId(getValue(tds, 4));
            domain.setName(getValue(tds, 3));
            domain.setCompany(getValue(tds, 11));
            domain.setArea(AreaUtil.getAreaInfo(getValue(tds,11)));
            domain.setDemand(getValue(tds, 5));
            String remark = getValue(tds, 28);
            try {
                domain.setDispatchUser(getValue(tds, 28).split("【")[1].split("】")[0]);
            } catch (Exception e) {
                domain.setDispatchUser("");
            }
            try {
                domain.setRelateteam(getValue(tds, 28).split("【")[2].split("】")[0]);
            } catch (Exception e) {
                domain.setRelateteam("");
            }
            try {
                domain.setVersion(getValue(tds, 28).split("【")[3].split("】")[0]);
            } catch (Exception e) {
                domain.setVersion("");
            }
//                setVersion(getValue(tds,14));
            domain.setConfigTime(getConfigTime(getValue(tds, 16)));
            domain.setStatus(getValue(tds, 17));
            domain.setStartTime(getStartTime(domain.getDevelopTaskId()));
            domain.setUser("");
            domain.setTransDepartment("");
            domain.setRemark(getValue(tds, 28));
            domain.setWorkload(getValue(tds, 29));
            list.add(domain);
        }
        return list;
    }

    private LocalDateTime getConfigTime(String value) {
        if (StringUtils.isEmpty(value)){
            return null;
        }
        try{
            return LocalDateTime.parse(value,DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss"));
        }catch (Exception e){
            return null;
        }
    }

    private LocalDate getStartTime(String developTaskId) {
        try{
            if (StringUtils.isEmpty(developTaskId)){
                return null;
            }else {
                String temp = developTaskId.replace("KF","");
                temp = temp.split("_")[0];
                return LocalDate.parse(temp,DateTimeFormatter.ofPattern("yyyyMMdd"));
            }
        }catch (Exception e){
            e.printStackTrace();
        }
        return null;
    }

    private String getValue(Elements tds, int i) {
        if (tds.size() > i) {
            return tds.get(i).text();
        }
        return "";
    }

}