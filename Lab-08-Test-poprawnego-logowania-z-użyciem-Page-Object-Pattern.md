# Lab 08
<br/>

1. Stwórz nową klasę w folderze `Tests` o nazwie `Lab08CorrectLoginTestPop`
2. Stwórz metodę testową `ShouldLogin` w klasie `Lab08CorrectLoginTestPop`:
    ```csharp
    [Test]
    public void ShouldLogin()
    {
    }
    ```
3. Stwórz instancję `IWebDrivera` (ustaw implicit wait, zmaksymalizuj okno przeglądarki) w metodzie `ShouldLogin`:
    ```csharp
    IWebDriver driver = new ChromeDriver();
    driver.Manage().Timeouts().ImplicitWait = TimeSpan.FromSeconds(10);
    driver.Manage().Window.Maximize();
    ```
4. Wejdź na stronę "http://spc-app-sprint4.azurewebsites.net/":
    ```csharp
    driver.Navigate().GoToUrl("http://spc-app-sprint4.azurewebsites.net/");
    ```
5. Stwórz instancję klasy `LoginPage` (przekaż driver jako argument) i przypisz ją do zmiennej `loginPage` typu `LoginPage`:
    ```csharp
    LoginPage loginPage = new LoginPage(driver);
    ```
6. Na obiekcie `loginPage` wywołaj metodę `TypeEmail` i jako argument przekaż tekst "test@test.com":
    ```csharp
    loginPage.TypeEmail("test@test.com");
    ```
7. Analogicznie wywołaj metodę `typePassword` z argumentem "Test1!".
8. Na obiekcie `loginPage` wywołaj metodę `SubmitLogin` i całość przypisz do zmiennej `homePage` typu `HomePage`:
    ```csharp
    HomePage homePage = loginPage.submitLogin();
    ```
9.  Metoda `submitLogin` zwraca nam instancję obiektu `HomePage`, a więc w tej klasie zdefiniujemy element jakiego oczekujemy po zalogowaniu.
10. W klasie `HomePage` zdefiniuj publiczną właściwość (property) `WelcomeElm` typu `IWebElement` z odpowiednim selektorem (szukamy elementu zawierającego tekst "Welcome test@test.com"):
    ```csharp
    public IWebElement WelcomeElm => this.Driver.FindElement(By.CssSelector(".profile_info>h2"));
    ```
11. W teście wykonaj odpowiednie asercje sprawdzające czy element `WelcomeElm` jest wyświetlony zawiera frazę "Welcome":
    ```csharp
    Assert.IsTrue(homePage.WelcomeElm.Displayed);
    Assert.IsTrue(homePage.WelcomeElm.Text.Contains("Welcome"));
    ```
12. Zamknij instancję `WebDriver`-a:
    ```csharp
    driver.Quit();
    ```

---
<details>
  <summary>Lab08CorrectLoginTestPop:</summary>

```csharp

using CSharpSeleniumTests.Pages;
using OpenQA.Selenium;
using OpenQA.Selenium.Chrome;

namespace CSharpSeleniumTests.Tests
{
    internal class Lab08CorrectLoginTestPop
    {
        [Test]
        public void ShouldLogin()
        {
            IWebDriver driver = new ChromeDriver();
            driver.Manage().Timeouts().ImplicitWait = TimeSpan.FromSeconds(10);
            driver.Manage().Window.Maximize();
            driver.Navigate().GoToUrl("http://spc-app-sprint4.azurewebsites.net/");

            LoginPage loginPage = new LoginPage(driver);
            loginPage.TypeEmail("test@test.com");
            loginPage.TypePassword("Test1!");

            HomePage homePage = loginPage.SubmitLogin();
            Assert.IsTrue(homePage.WelcomeElm.Displayed);
            Assert.IsTrue(homePage.WelcomeElm.Text.Contains("Welcome"));

            driver.Quit();
        }
    }
}
```
</details>
