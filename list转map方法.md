# list转map用于减少对嵌套循环对于数据库的访问
## 场景说明
主表A数据，主表B数据，A表与B表以某个属性field关联时，操作时需根据field，查询B表数据操作。
## 使用说明
可将B表数据全量查处后，将List<B>转为以field作为key，以B作为value的map。
遍历A时可根据field映射数据进行相关操作，减少对DB的访问。
## DEMO
### 传统的处理方法
````
    List<A> aList = ...;
    for(A obj : aList){
        List<B> bList = 'select * from t_b where field = obj.field';//循环多次访问数据库查询数据
        for(B obj : bList){
            ......操作
        }
    }
````
### 优化后处理方法
````
    List<A> aList = ...;
    List<B> bList = 'select * from t_b';//进行一次查询全量数据
    Map<field, Object> map = list2Map(bList); 
    for(A obj : aList){
        Object entityB = map.get(obj.getField());
        ......操作
    }
````
# 代码
````
/**
     * 将list对象转换为map对象，存在相同key存在多个对象时以list作为value存在
     *
     * @param sourList    源list对象
     * @param keyPropName key属性名称
     * @param c           集合的范型对象用来反射
     * @param <K>         map的key类型
     * @param <V>         源list对象的范型类型
     * @return key-value的hashMap
     * @throws IntrospectionException
     * @throws InvocationTargetException
     * @throws IllegalAccessException
     * @Author leixiaolong
     * @Date 2018-07-22
     */
    private static <K, V> Map<K, Object> list2Map(List<V> sourList, String keyPropName, Class<V> c)
            throws IntrospectionException, InvocationTargetException, IllegalAccessException {
        Map<K, Object> map = new HashMap<>();
        PropertyDescriptor propDesc = new PropertyDescriptor(keyPropName, c);
        Method methodGetKey = propDesc.getReadMethod();
        for (int i = 0; i < sourList.size(); i++) {
            K key = (K) methodGetKey.invoke(sourList.get(i));
            V value = sourList.get(i);

            Object obj = map.get(key);
            if (null == obj) {//map中不存在相同key数据
                map.put(key, value);
                continue;
            }

            /* 存在相同key数据时，将相同key属性的元素进行list转换,避免数据覆盖 */
            List<V> list = null;
            if (obj instanceof List) {
                list = (List<V>) obj;
                list.add(value);
            } else {
                list = new ArrayList<>();
                list.add((V) obj);
                list.add(value);
            }
            map.put(key, list);
        }
        return map;
    }

    public static void main(String[] args) {
        class Demo {
            private String engName;
            private String chnName;

            public Demo(String engName, String chnName) {
                this.engName = engName;
                this.chnName = chnName;
            }

            public String getEngName() {
                return engName;
            }

            public void setEngName(String engName) {
                this.engName = engName;
            }

            public String getChnName() {
                return chnName;
            }

            public void setChnName(String chnName) {
                this.chnName = chnName;
            }
        }
        List list = new ArrayList();

        Demo dm1 = new Demo("jason", "杰森1");
        Demo dm2 = new Demo("jason", "杰森大战弗莱迪");
        Demo dm3 = new Demo("tom", "汤姆猫");
        Demo dm4 = new Demo("jackson", "乔丹");
        Demo dm5 = new Demo("jackson", "杰克逊");
        Demo dm6 = new Demo("jackson", "json串");

        list.add(dm1);
        list.add(dm2);
        list.add(dm3);
        list.add(dm4);
        list.add(dm5);
        list.add(dm6);

        try {
            Map<String, Object> map = list2Map(list, "engName", Demo.class);

            System.out.println(map);

            System.out.println(map.toString());
        } catch (Exception ex) {
            ex.printStackTrace();
        }

    }
````
