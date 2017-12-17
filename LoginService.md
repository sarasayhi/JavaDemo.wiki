@Service
public class LoginService {

    private final static Logger logger = LoggerFactory.getLogger(LoginService.class);

    @Value("${oreo.exportPath}")
    private String exportPath;

    @Autowired
    private DevelopTaskService developTaskService;

//    @PostConstruct
//    public void init(){
//        RequestHandler requestHandler = RequestHandler.getHandler();
//        boolean success = requestHandler.login();
//        UserClient client = login("shaoyilan","Shao@1234")
//        if (success){
//            logger.info("登录成功");
//            LocalDate endDate = LocalDate.now();
//            LocalDate startDate = endDate.minusMonths(3);
//            developTaskService.export(startDate,endDate);
//        }else {
//            logger.info("登录失败");
//        }
//    }


    public UserClient login(String u, String p) {
        UserClient client = new UserClient(u,p);
        RequestHandler handler = RequestHandler.getHandler(u,p);
        client.setHandler(handler);
        boolean success = handler.login();
        if (success){
            client.setLogged(true);
        }
        return client;
    }
}