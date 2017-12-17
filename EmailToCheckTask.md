@Configuration
@EnableScheduling // 启用定时任务
public class EmailToCheckTask {

    private final static Logger logger = LoggerFactory.getLogger(EmailToCheckTask.class);
   // private  String sendsTo[] = { };// 收件人
    private  String sendsTo[] ={"",""};
    @Scheduled(cron = "0 15 10 20 * ?") // 每个月20号提醒
    public void sendEmailToTips(){
            // 1. 创建一封邮件
            Properties props = new Properties();                // 用于连接邮件服务器的参数配置（发送邮件时才需要用到）
            props.put("mail.smtp.host", "hikml3.hikvision.com.cn");  //设置服务器地址
            props.put("mail.smtp.auth", "true");
            Session session= Session.getDefaultInstance(props); // 根据参数配置，创建会话对象（为了发送邮件准备的）
            session.setDebug(true);
             MimeMessage message = new MimeMessage(session);     // 创建邮件对象
            try {
              //  MimeMessage message = new MimeMessage(session,this.getClass().getResourceAsStream("/EmailToCheck.eml"));
                // 2. From: 发件人
                //    其中 InternetAddress 的三个参数分别为: 邮箱, 显示的昵称(只用于显示, 没有特别的要求), 昵称的字符集编码
                message.setFrom(new InternetAddress("shaoyilan@hikvision.com.cn", "shaoyilan", "UTF-8"));
                // 3. To: 收件人
                InternetAddress[] sendTo = new InternetAddress[sendsTo.length];
                for (int i = 0; i < sendsTo.length; i++) {
                    logger.info("代码审核提醒发送到:" + sendsTo[i]);
                    sendTo[i] = new InternetAddress(sendsTo[i]);
                }

                message.setRecipients(javax.mail.internet.MimeMessage.RecipientType.TO, sendTo);
                //    Cc: 抄送（可选）
                message.setRecipient(MimeMessage.RecipientType.CC, new InternetAddress("", ""));
                        // 4. Subject: 邮件主题
                message.setSubject("代码审核提醒", "UTF-8");
                // 5. Content: 邮件正文（可以使用html标签）
                message.setContent("来自定时提醒：代码审核快到截止时间，别忘记提交了，筒子们。0.0", "text/html;charset=UTF-8");
                // 6. 设置显示的发件时间
                message.setSentDate(new Date());
                // 7. 保存前面的设置
                message.saveChanges();
                // 发送邮件
                Transport transport = session.getTransport("smtp");
                // 连接服务器的邮箱
                transport.connect("", "", "");
                // 把邮件发送出去
                transport.sendMessage(message, message.getAllRecipients());
                transport.close();
            } catch (Exception e) {
                e.printStackTrace();
            }
        }
}