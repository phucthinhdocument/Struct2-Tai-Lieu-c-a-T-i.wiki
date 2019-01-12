Các thẻ trong Struct2 :
 <s:properties value="name">
--> thẻ dùng khi lấy giá trị của một bean.value="name" .nghĩa là lấy giá trị của thuộc tính 'name' trong bean đó.
<s:url value="/action" />

--->thẻ này dùng để lấy giá trị đường dẫn trong struct .Thường đi kèm với thẻ a <a href='<s:url value="/user"/>'> test</a> .
<s:text name="error.message.check" />

---> Thẻ này dùng để lấy giá trị message.properties

![](http://cdn.dzone.com/static/images/vaannila/struts2/UITag1Pic1.gif)

<s:form action="Register">

<s:textfield name="userName" label="User Name" />

<s:password name="password" label="Password" />

<s:radio name="gender" label="Gender" list="{'Male','Female'}" />

<s:select name="country" list="countryList" listKey="countryId" listValue="countryName" headerKey="0" headerValue="Country" label="Select a country" />

<s:textarea name="about" label="About You" />

<s:checkboxlist list="communityList" name="community" label="Community" />

<s:checkbox name="mailingList"
label="Would you like to join our mailing list?" />
<s:submit />

</s:form>