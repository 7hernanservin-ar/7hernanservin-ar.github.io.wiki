## Localizadores de Selenium


 1. By.id("string")
  . By locator = By.id("id_del_elemento");
 
 2. By.name("string")
  . By locator_name =  By.name("name_element");
 
 3. By.className("class");
  . By locator_className =  By.className("clase_del_elemento");
 
 4. By.tagName("tag)
  . By locator_tagName = by.tagName(tag); 
 
 5. By.linkText("string")
  . By locator_linkText = By.linkTaxt(linkText)

 6. By.partialLinkText("string")
  . By locator_partialLinkText("Texto_parcial");

 7. By.cssSelector("string")
  . By locator_cssSelector = By.cssSelect("Input[name=]");

 8. By.xpath("string")
    By locator_Xpath("//input[@name='q']");

 9. JavaScript
    Javascript js = (JavascriptExecutor) driver;
    WebElement searchbox = (WebElement)js.executeScript("return document.getElementByName");



