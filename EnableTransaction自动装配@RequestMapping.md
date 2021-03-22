事务管理是基于SpringAOP,面向切面的编程
AOP的原理JDK动态代理,Cglib动态代理


路由
@RequestMapping("passport”)

//@RequestParam这代表它是请求类型的参数,而不是路径参数
public int usernameIsExist(@RequestParam String username){

}