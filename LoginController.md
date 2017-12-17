import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestMethod;

import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import java.io.IOException;
import java.util.Objects;

@Controller
public class LoginController extends BaseController {

    private final static Logger logger = LoggerFactory.getLogger(LoginController.class);

    @Autowired
    private LoginService loginService;

    @Value("${oreo.userName}")
    private String userName;

    @Value("${oreo.password}")
    private String password;

    @Value("${oreo.oau}")
    private String oau;

    @Value("${oreo.oap}")
    private String oap;

    @RequestMapping(value = "login", method = RequestMethod.GET)
    public String login() {
        return "login";
    }

    @RequestMapping(value = "login", method = RequestMethod.POST)
    public String login(HttpServletRequest request, HttpServletResponse response, String u, String p, Model model) {
        if (!Objects.equals(u, userName) || !Objects.equals(p, password)) {
            model.addAttribute("errorInfo", "登录失败");
            return "login";
        }
        UserClient client = loginService.login(oau, oap);
        if (client.isLogged()) {
            request.getSession().setAttribute(CONST.USER_CLIENT_KEY, client);
            request.getSession().setMaxInactiveInterval(-1);
            try {
                response.sendRedirect("list");
            } catch (IOException e) {
                e.printStackTrace();
            }
        } else {
            model.addAttribute("errorInfo", "登录失败");
        }
        return "login";
    }

}