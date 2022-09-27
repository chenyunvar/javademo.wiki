代理模式中代理类和被代理类提供同样的行为，比如实现同一个接口，代理类内部持有对被代理类的引用，在代理类中调用被代理类的方法。

访问者通过调用代理类的方法进而调用被代理类的方法。对调用者来说似乎没有差别，但是在代理类的方法里调用被代理类的方法前后可以增加额外的功能逻辑，这样就可以实现目标方法的增强效果。如下图的结构：
 
![image](https://user-images.githubusercontent.com/64128942/192420624-6dd60685-2f23-4fba-acb3-62656c39c5f2.png)

静态代理通过编写代理类的静态代码实现代理。测试代码如下：
```
//测试业务接口
public interface BizService{
    void querySkuStock();
}

//测试业务接口实现类
public class BizServiceImpl implements BizService {
    @Override
    public void querySkuStock(){
        //doSomething...
    }
} 

//静态代理类
public class BizServiceProxy implements BizService {
    private BizServiceImpl bizServiceImpl;
    public BizServiceProxy(BizServiceImpl bizServiceImpl){
        this.bizService= bizService;
    }
    public void querySkuStock(){
        log.info("querySkuStock开始...");
        bizServiceImpl.querySkuStock();
        log.info("querySkuStock结束...");
    }
}

//测试调用
@Test
public void testBizServiceProxy(){
    BizServiceProxy bizServiceProxy = new BizServiceProxy(new BizServiceImpl());
    bizServiceProxy.querySkuStock();
}
```
这种静态代理的方式存在一个最大的问题就是对目标方法的调用逻辑写死在代理类方法里面，也就是每一个被代理类的方法都是不同的，需要创建同样个数的代理类才能实现对不同被代理类的调用。为了解决这个问题，动态代理应运而生，它的解决思路就是将对目标类的调用提取出来抽象成一个接口，在这个接口的实现类里面去实现具体的调用逻辑。结构如下图：

![image](https://user-images.githubusercontent.com/64128942/192420821-8be98c2d-5b77-401b-a473-cd1c9094bf40.png)
动态代理中用的比较多的两种：JDK动态代理、CGLIB动态代理。

## JDK动态代理
使用JDK的java.lang.reflect.Proxy类的newProxyInstance方法实现的代理。用一个测试接口看下具体实现：
```
//测试接口
public interface JdkProxyDemoService {     
    void queryTrs();
}

//测试接口的实现类
@Service
public class JdkProxyDemoServiceImpl implements JdkProxyDemoService {
        public void queryTrs() {
            log.info("业务方法执行...");
        }
}

//自定义调用处理器
public class LycJdkProxyInvocationHandler implements InvocationHandler {
	private Object targetObj;
	public LycJdkProxyInvocationHandler(Object targetObj) {
	   this.targetObj = targetObj;
	}

	//proxy 被代理对象     method 目标对象中的方法对象    args 方法对象的参数    
	@Override
	public Object invoke(Object proxy, Method method, Object[] args) throws Throwable {
		System.out.println("执行之前...");
		Object rtnObj = method.invoke(targetObj, args);
		System.out.println("执行之后...");
		return rtnObj;
	}
}

//测试调用代理类的方法
public class LycAspectTest {

    public static void main(String[] args) {
        JdkProxyDemoService targetService = new JdkProxyDemoServiceImpl();

        InvocationHandler h = new LycJdkProxyInvocationHandler(targetService); 
        Object proxyInstance = Proxy.newProxyInstance(targetService.getClass().getClassLoader(),targetService.getClass().getInterfaces(), h); 
 
        JdkProxyDemoService jdkProxyDemoService = (JdkProxyDemoService) proxyInstance;
        jdkProxyDemoService.queryTrs();
    }
}
```
通过配置VM参数可以将动态生成的代理类的字节码文件保存到本地，方便观察分析代理类的结构。
> JDK8及以前版本：-Dsun.misc.ProxyGenerator.saveGeneratedFiles=true

> JDK8以后版本：-Djdk.proxy.ProxyGenerator.saveGeneratedFiles=true

生成的代理类如下：
![image](https://user-images.githubusercontent.com/64128942/192421359-618316bd-8b17-4052-bad1-8fb5052e1c64.png)
可以看到JDK动态代理生成的代理类默认是继承Proxy，并实现了被代理类实现的接口，在实现的接口方法里面调用InvocationHandler的invoke方法，这就是前面说的将对目标方法的调用抽象到接口中，在接口的实现类里面定义具体的调用逻辑，这里就可以增加额外的功能，对目标方法进行增强。

从代理类的结构也可以看出来，为什么说JDK动态代理是对接口的代理，因为Java是单继承的，这个代理类默认已经继承了Proxy也就不能再继承其他类了。

JDK动态代理除了需要被代理类是接口类还存在一个问题，因为它是实现被代理类实现的接口方法，如果被代理类有个私有的方法，这种方式生成的代理类就无法对这个私有方法进行代理了，对于这些局限性CGLIB动态代理就能很好的解决。

## CGLIB动态代理
对类进行代理。code generator library代码生成库，动态的生成字节码对象。同样通过一个测试类来看下具体实现：
```
//测试类
public class CglibProxyDemo {
    public void queryCost() {
        log.info("业务方法执行查询成本...");
    }
}

//测试调用处理
public class LycCglibProxyInterceptor implements MethodInterceptor {
    // proxy:代理对象 method:目标对象中的方法 args:目标对象中的方法 methodProxy:代理对象中的代理方法对象
    @Override
    public Object intercept(Object proxy, Method method, Object[] args, MethodProxy methodProxy) throws Throwable {
        System.out.println("执行之前....");
        Object rtnObj = methodProxy.invokeSuper(proxy, args);
        System.out.println("执行之后....");
        return rtnObj;
    }
}


//测试代理类生成及调用
public class LycAspectTest {
    public static void main(String[] args) {
        // 创建空的字节码对象
        Enhancer enhancer = new Enhancer();
        // 设置字节码对象的父类也就是目标类
        enhancer.setSuperclass(CglibProxyDemo.class);
        //创建回调对象
        Callback callback = new LycCglibProxyInterceptor();@1
        // 设置字节码对象的回调方法
        enhancer.setCallback(callback);
        // 得到代理对象
        CglibProxyDemo cglibProxyDemo = (CglibProxyDemo) enhancer.create();
        // 调用方法
        cglibProxyDemo.queryCost();    
   }
}
```



