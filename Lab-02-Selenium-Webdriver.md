# Lab 02
<br/>

1. W prjekcie CSharpSeleniumTests stwórz folder `Tests`, a w nim utwórz klasę testwą  o nazwie `Lab02PlayWithSelenium` (prawy klik na folderze Tests >> Add >> Class...)
2. W utworzonej klasie stwórz metodę testową `PlayWithSelenium`:
   ```csharp
   [Test]
   public void PlayWithSelenium()
   { 
   }
   ```
3. W metodzie zdefiniuj zmienną `driver` typu `IWebDriver` i przypisz do niej nową instancję `ChromeDriver`:
    ```csharp
    IWebDriver driver = new ChromeDriver();
    ```
4. W zakladce `Test` kliknij w opcję `TestExplorer` - otworzy się okienko z testami.
5. W oknie Test Explorer znajdź test `PlayWithSelenium` i uruchom go zielonym przyciskiem `Run` - powinna się uruchomić przeglądarka Chrome.
6. Ustaw implicit wait na 10 sec. (czekanie na elementy):
    ```csharp
    driver.Manage().Timeouts().ImplicitWait = TimeSpan.FromSeconds(10);
    ```
7. Zmaksymalizuj okno przeglądarki (przetestuj uruchamiając test jak w pkt. 5):
    ```csharp
    driver.Manage().Window.Maximize();
    ```
8. Wejdź na stronę http://google.pl (przetestuj):
    ```csharp
    driver.Navigate().GoToUrl("https://google.com");
    ```
9. Znajdź na stronie przycisk "Zgadzam się" przypisz do zmiennej `agreeBtn` i kliknij w niego. Aby znaleźć odpowiedni CSS selektor kliknij prawym przyciskiem myszy na przycisku i wybierz opcję `Zbadaj` (Inspect), a następnie znajdź przycisk w HTML-u i zdefiniuj odpowiedni selektor.
    ```csharp
    IWebElement agreeBtn = driver.FindElement(By.CssSelector("#L2AGLb"));
    agreeBtn.Click();
    ```
10. Znajdź na stronie pole do wpisywania tekstu przypisz do zmiennej `searchTxt` i wpisz w pole tekst "Quality Assurance", a następnie zatwierdź klawiszem `Enter`:
    ```csharp
    IWebElement searchTxt = driver.FindElement(By.CssSelector("input[name=q]"));
    searchTxt.SendKeys("Quality Assurance" + Keys.Enter);
    ```
11. Zamknij przeglądarkę:
    ```csharp
    driver.Quit();
    ```

---
<details>
  <summary>Rozwiązanie:</summary>

```csharp
[Test]
public void PlayWithSelenium()
{
    IWebDriver driver = new ChromeDriver();
    driver.Manage().Timeouts().ImplicitWait = TimeSpan.FromSeconds(10);
    driver.Manage().Window.Maximize();
    driver.Navigate().GoToUrl("https://google.com");
    
    IWebElement agreeBtn = driver.FindElement(By.CssSelector("#L2AGLb"));
    agreeBtn.Click();
    
    IWebElement searchTxt = driver.FindElement(By.CssSelector("input[name=q]"));
    searchTxt.SendKeys("Quality Assurance" + Keys.Enter);

    driver.Quit();
}
```
</details>