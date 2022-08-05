# Lab 03
<br/>

1. Stwórz nową klasę w folderze `test\java` o nazwie `Lab03CorrectLoginTest`
2. Stwórz metodę testową `CorrectLoginTest` w klasie `Lab03CorrectLoginTest`:
    ```csharp
    [Test]
    public void CorrectLoginTest()
    {
    }
    ```
3. Otwórz przeglądarkę, ustaw implicit wait, zmaksymalizuj, w metodzie `CorrectLoginTest`:
    ```csharp
    IWebDriver driver = new ChromeDriver();
    driver.Manage().Timeouts().ImplicitWait = TimeSpan.FromSeconds(10);
    driver.Manage().Window.Maximize();
    ```
4. Wejdź na stronę „http://spc-app-sprint4.azurewebsites.net/”:
    ```csharp
    driver.Navigate().GoToUrl("http://spc-app-sprint4.azurewebsites.net/");
    ```
5. Znajdź na stronie pole do wpisywania adresu email, przypisz to pole do zmiennej `emailTxt` i wpisz w pole tekst "test@test.com":
    ```csharp
    IWebElement emailTxt = driver.FindElement(By.CssSelector("#Email"));
    emailTxt.SendKeys("test@test.com");
    ```
6. Znajdź na stronie pole do wpisywania hasła, przypisz to pole do zmiennej `passwordTxt` i wpisz w pole tekst "Test1!" (podobnie jak w pkt. 5).
7. Znajdź na stronie przycisk "Log in", przypisz go do zmiennej `loginBtn`, a następnie kliknij w przycisk:
    ```csharp
    IWebElement loginBtn = driver.FindElement(By.CssSelector("button[type=submit]"));
    loginBtn.Click();
    ```
8. Po zalogowaniu znajdź na stronie element zawierający tekst "Welcome test@test.com" i przypisz go do zmiennej `welcomeElm`:
    ```csharp
    IWebElement welcomeElm = driver.FindElement(By.CssSelector(".profile_info>h2"));
    ```
9. Wykonaj asercję sprawdzającą czy element `welcomeElm` wyświetla się na stronie:
    ```csharp
    Assert.IsTrue(welcomeElm.Displayed);
    ```
10. Pobierz tekst z elementu `welcomeElm` i wykonaj asercję czy podany tekst zawiera frazę "Welcome":
    ```csharp
    Assert.IsTrue(welcomeElm.Text.Contains("Welcome"));
    ```
11. Zamknij instancję WebDrivera:
    ```csharp
    driver.Quit();
    ```

---
<details>
  <summary>Rozwiązanie:</summary>

```csharp
[Test]
public void CorrectLoginTest()
{
    IWebDriver driver = new ChromeDriver();
    driver.Manage().Timeouts().ImplicitWait = TimeSpan.FromSeconds(10);
    driver.Manage().Window.Maximize();
    driver.Navigate().GoToUrl("http://spc-app-sprint4.azurewebsites.net/");

    IWebElement emailTxt = driver.FindElement(By.CssSelector("#Email"));
    emailTxt.SendKeys("test@test.com");

    IWebElement passwordTxt = driver.FindElement(By.CssSelector("#Password"));
    passwordTxt.SendKeys("Test1!");

    IWebElement loginBtn = driver.FindElement(By.CssSelector("button[type=submit]"));
    loginBtn.Click();

    IWebElement welcomeElm = driver.FindElement(By.CssSelector(".profile_info>h2"));
    Assert.IsTrue(welcomeElm.Displayed);
    Assert.IsTrue(welcomeElm.Text.Contains("Welcome"));

    driver.Quit();
}
```
</details>