##   @ResponseBody


    说的都是一个意思，就是 @ResponseBody 用于对方法进行注释， 表示该方法的返回的结果将直接写入 HTTP 响应正文（Http Response Body）中。我之前控制层代码里有返回值，类型为 CommonReturnType 的通用返回值类型，我把返回值去掉后，方法改为 void，无任何返回值， 虽然在前端的调试中，各种数据依然正常，但是前端页面获取不到控制层方法的返回值，在 response body 中无内容，导致点击前端页面的按钮不会有任何现象发生，虽然此时后端逻辑正确无误，数据库入库操作都实现了。所以我这里必须给该方法一个返回值，且要通过注解形式将返回值加到 Http response body 中。 如果没有这个注解，就会抛出上面的 responseText 异常信息