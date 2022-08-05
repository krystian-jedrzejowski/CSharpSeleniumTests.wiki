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
3. Stwórz instancję WebDrivera (ustaw implicit wait, zmaksymalizuj) w metodzie `correctLoginTest`:
    ```java
    System.setProperty("webdriver.chrome.driver", "c:/dev/driver/chromedriver.exe");
    WebDriver driver = new ChromeDriver();
    driver.manage().timeouts().implicitlyWait(Duration.ofSeconds(10));
    driver.manage().window().maximize();
    ```
4. Wejdź na stronę „http://localhost:4444/”:
    ```java
    driver.get("http://localhost:4444/");
    ```
5. Znajdź na stronie pole do wpisywania adresu email, przypisz to pole do zmiennej `emailTxt` i wpisz w pole tekst "test@test.com":
    ```java
    WebElement emailTxt = driver.findElement(By.cssSelector("#Email"));
    emailTxt.sendKeys("test@test.com");
    ```
6. Znajdź na stronie pole do wpisywania hasła, przypisz to pole do zmiennej `passwordTxt` i wpisz w pole tekst "Test1!" (podobnie jak w pkt. 5).
7. Znajdź na stronie przycisk "Log in", przypisz go do zmiennej `loginBtn`, a następnie kliknij w przycisk:
    ```java
    WebElement loginBtn = driver.findElement(By.cssSelector("button[type=submit]"));
    loginBtn.click();
    ```
8. Po zalogowaniu znajdź na stronie element zawierający tekst "Welcome test@test.com" i przypisz go do zmiennej `welcomeElm`:
    ```java
    WebElement welcomeElm = driver.findElement(By.cssSelector(".profile_info>h2"));
    ```
9. Wykonaj asercję sprawdzającą czy element `welcomeElm` wyświetla się na stronie:
    ```java
    Assert.assertTrue(welcomeElm.isDisplayed());
    ```
10. Pobierz tekst z elementu `welcomeElm` i wykonaj asercję czy podany tekst zawiera frazę "Welcome":
    ```java
    Assert.assertTrue(welcomeElm.getText().contains("Welcome"));
    ```
11. Zamknij instancję WebDrivera:
    ```java
    driver.quit();
    ```

---
<details>
  <summary>Rozwiązanie:</summary>

```java
@Test
public void correctLoginTest() {
    System.setProperty("webdriver.chrome.driver", "c:/dev/driver/chromedriver.exe");
    WebDriver driver = new ChromeDriver();
    driver.manage().timeouts().implicitlyWait(Duration.ofSeconds(10));
    driver.manage().window().maximize();

    driver.get("http://localhost:4444/");

    WebElement emailTxt = driver.findElement(By.cssSelector("#Email"));
    emailTxt.sendKeys("test@test.com");

    WebElement passwordTxt = driver.findElement(By.cssSelector("#Password"));
    passwordTxt.sendKeys("Test1!");

    WebElement loginBtn = driver.findElement(By.cssSelector("button[type=submit]"));
    loginBtn.click();

    WebElement welcomeElm = driver.findElement(By.cssSelector(".profile_info>h2"));
    Assert.assertTrue(welcomeElm.isDisplayed());
    Assert.assertTrue(welcomeElm.getText().contains("Welcome"));

    driver.quit();
}
```
</details>