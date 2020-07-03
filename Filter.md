创建filter：

    public class ResposeFilter: IFilter
    {
        public object Filter(object value, Type retType, Parameters parameters, ServiceChannel serviceChannel)
        {
            if (retType == typeof(string))
                return value;
            if (value == null)
                return value;
            Console.WriteLine(value.ToString());
        }

        public bool IsFilter(object value)
        {
            if (value is string)
            {
                return true;
            }
            return false;
        }
    }

使用filter：

    ResposeFilter filter=new ResposeFilter();
    HttpClientSetting setting=new HttpClientSetting();
    setting.Filters.add(filter);