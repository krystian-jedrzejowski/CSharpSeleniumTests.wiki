# Lab 07
<br/>

1. Stwórz nowy folder o nazwie `Pages`, a następnie w folderze `Pages` stwórz klasę o nazwie `LoginPage`.
   ![image](https://user-images.githubusercontent.com/1032741/186399226-83c94817-1bca-4d18-862b-68054c684926.png)

2. W klasie `LoginPage` zdefiniuj zmienną o nazwie `Driver` typu `IWebDriver` z dostępem typu `protected` (dostępna w klasie oraz w klasach, które rozszerzają daną klasę):
    ```csharp
    protected IWebDriver Driver;
    ```
3. Zdefiniuj konstruktor, który jako argument przyjmuje instancję `IWebDrivera` i przypisuje ją do zdefiniowanej w pkt. 2 zmiennej:
    ```csharp
    public LoginPage(IWebDriver driver)
        {
            this.Driver = driver;
        }
    ```
4. Zdefiniuj prywatną właściwość (property) typu `IWebElement` o nazwie `EmailTxt` oraz przypisz do niej wartość: `this.Driver.FindElement(By.CssSelector("#Email"))`:
    ```csharp
    private IWebElement EmailTxt => this.Driver.FindElement(By.CssSelector("#Email"));
    ```
5. Analogicznie jak w punkcie 4 dodaj właściwości `PasswordTxt`, `LoginBtn` z odpowiednimi selektorami.
6. Do klasy `LoginPage` dodaj metodę publiczną `TypeEmail`, która jako argument przyjmuje parametr typu `String`. W ciele metody wyczyść tekst w odpowiednim "WebElemencie" oraz wpisz w niego tekst podany jako argument metody. Metoda musi zwracać typ `LoginPage`:
    ```csharp
    public LoginPage TypeEmail(string email)
    {
        EmailTxt.Clear();
        EmailTxt.SendKeys(email);
        return this;
    }
    ```
7. Dodaj analogiczną metodę `TypePassword`.
8. Dodaj metodę `SubmitLogin`, która klika w WebElement `LoginBtn`. Metoda ta po zalogowaniu przechodzi na "Home Page", a więc musi zwracać nam obiekt typu `HomePage`:
    ```csharp
    public HomePage SubmitLogin()
    {
        LoginBtn.Click();
        return new HomePage(Driver);
    }
    ```
9.  Aktualnie IntelliJ podświetla nam `HomePage` na czerwono ponieważ taka klasa nie istnieje. Aby to naprawić dodaj ją jak poniżej (zdefiniuj zmienną `Driver` i konstruktor analogicznie jak w klasie `LoginPage`):
   ![image](https://user-images.githubusercontent.com/1032741/186399602-08076b13-dfd9-40a0-bf4c-cb6131db370f.png)
10. W klasie `LoginPage` dodaj metodę `SubmitLoginWithFailure`, która jak metoda z punktu 9 klika w `LoginBtn`, ale zwraca obiekt typu `LoginPage` (w tym wypadku instancję samej siebie czyli this):
    ```csharp
    public LoginPage SubmitLoginWithFailure()
    {
        LoginBtn.Click();
        return this;
    }
    ```

---
<details>
  <summary>LoginPage:</summary>

```csharp
using OpenQA.Selenium;

namespace CSharpSeleniumTests.Pages
{
    internal class LoginPage
    {
        protected IWebDriver Driver;

        public LoginPage(IWebDriver driver)
        {
            this.Driver = driver;
        }

        private IWebElement EmailTxt => this.Driver.FindElement(By.CssSelector("#Email"));
        private IWebElement PasswordTxt => this.Driver.FindElement(By.CssSelector("#Password"));
        private IWebElement LoginBtn => this.Driver.FindElement(By.CssSelector("button[type=submit]"));


        public LoginPage TypeEmail(string email)
        {
            EmailTxt.Clear();
            EmailTxt.SendKeys(email);
            return this;
        }

        public LoginPage TypePassword(string password)
        {
            PasswordTxt.Clear();
            PasswordTxt.SendKeys(password);
            return this;
        }

        public HomePage SubmitLogin()
        {
            LoginBtn.Click();
            return new HomePage(Driver);
        }

        public LoginPage SubmitLoginWithFailure()
        {
            LoginBtn.Click();
            return this;
        }
    }
}
```
</details>