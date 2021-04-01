创建api接口 filter：

    public class ResposeFilter: IMessageFilter
    {
        public object Filter(MessageFilterContext context)
        {
            if (context.RetType == typeof(string))
                return value;
            if (context.NewValue== null)
                return value;
            Console.WriteLine(context.NewValue.ToString());
        }
    }

使用接口filter：
    HttpClientSetting.DefaultSetting.AddMessageFilter(new ResposeFilter());

创建异常处理filter：
    