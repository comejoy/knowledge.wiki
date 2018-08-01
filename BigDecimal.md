## double转BigDecimal小数精度变化
### 转换错误方法
> BigDecimal amount = new BigDecimal(long var);

### 解决方法
> 方法一：BigDecimal.valueOf(long var)
> 方法二：new BigDecimal(long var + "")