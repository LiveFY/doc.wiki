# 本次利用的是反射机制自动进行属性的设置，其中包括单类型和多类型的设置与实现。
`### import java.lang.reflect.Field;`
`### import java.lang.reflect.Method;`
`### import java.text.ParseException;`
`### import java.text.SimpleDateFormat;`
`### import java.util.Date;`

`### public class Demo1 {`
`###     public static void main(String[] args) {`
`###         String value = "empno:7369|ename:Smith|job:Clerk|salary:750.00|hiredate:1989-10-10|" +`
`###                 "dept.dname:财务部|dept.company.name:Oracle" ;`
`###         Emp emp = ClassInstanceFactory.create(Emp.class, value) ;`
`###         System.out.println("雇员编号：" + emp.getEmpno() + "姓名：" + emp.getEname() + "、职位：" + emp.getJob() + "、基本工资："`
`###                 + emp.getSalary() + "、雇佣日期：" + emp.getHiredate());`
`###         System.out.println(emp.getDept().getDname());`
`###         System.out.println(emp.getDept().getCompany().getName());`
`###     }`
`### }`

