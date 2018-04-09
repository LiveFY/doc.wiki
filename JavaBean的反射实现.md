本次准备利用反射机制自动进行属性的设置，其中包括单类型和多类型的设置与实现。
`import java.lang.reflect.Field;`
`import java.lang.reflect.Method;`
`import java.text.ParseException;`
`import java.text.SimpleDateFormat;`
`import java.util.Date;`

`public class Demo {`
    `public static void main(String[] args) {`
        `String value = "empno:7369|ename:Smith|job:Clerk|salary:750.00|hiredate:1989-10-10|" +`
                `"dept.dname:财务部|dept.company.name:Oracle" ;`
        `Emp emp = ClassInstanceFactory.create(Emp.class, value) ;`
        `System.out.println("雇员编号：" + emp.getEmpno() + "姓名：" + emp.getEname() + "、职位：" + emp.getJob() + "、基本工资："`
                `+ emp.getSalary() + "、雇佣日期：" + emp.getHiredate());`
        `System.out.println(emp.getDept().getDname());`
        `System.out.println(emp.getDept().getCompany().getName());`
    `}`
`}`




`/**`
 `* 类的实例化工厂`
 `* @author Administrator`
 `*`
 `*/`
`class ClassInstanceFactory {`
    `private ClassInstanceFactory() {}`
    `/**`
     `* 实例化对象的创建方法，该对象可以根据传入的字符串结构“属性:内容|属性:内容”`
     `* @param clazz 要进行反射实例化的Class类对象，有Class就可以反射实例化对象`
     `* @param value 要设置给对象的属性内容`
     `* @return 一个已经配置好属性内容的Java类对象`
     `*/`
    `public static <T> T create(Class<?> clazz,String value) {`
        `try {	// 如果要想采用反射进行简单Java类对象属性设置的时候，类中必须要有无参构造`
            `Object obj = clazz.getDeclaredConstructor().newInstance() ;`
            `BeanUtils.setValue(obj, value); // 通过反射设置属性`
            `return (T) obj ; // 返回对象`
        `} catch (Exception e) {`
            `e.printStackTrace();`
            `return null ;`
        `}`
    `}`
`}`