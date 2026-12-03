# Đầu ra thô từ AI: Page Object & Test Method cho Checkout (Y7)

> Ghi chú: Đầu ra nguyên văn từ AI khi yêu cầu sinh `CheckoutPage` và `CheckoutExtendedTests` bằng C# Selenium + NUnit mà không cung cấp cấu trúc framework hiện tại.

```csharp
using System;
using NUnit.Framework;
using OpenQA.Selenium;
using OpenQA.Selenium.Support.UI;
using SeleniumExtras.WaitHelpers;

namespace SauceDemo.Tests
{
    public class CheckoutPage
    {
        private readonly IWebDriver _driver;
        private readonly WebDriverWait _wait;

        // Locators for Checkout Step One
        private By FirstNameInput => By.Id("first-name");
        private By LastNameInput => By.Id("last-name");
        private By PostalCodeInput => By.Id("postal-code");
        private By ContinueButton => By.Id("continue");
        private By ErrorMessage => By.CssSelector("h3[data-test='error']");

        // Locators for Checkout Step Two
        private By ItemTotalLabel => By.CssSelector("div.summary_subtotal_label");
        private By TaxLabel => By.CssSelector("div.summary_tax_label");
        private By TotalLabel => By.CssSelector("div.summary_total_label");
        private By FinishButton => By.Id("finish");

        // Locators for Checkout Complete
        private By CompleteHeader => By.CssSelector("h2.complete-header");
        private By CompleteText => By.CssSelector("div.complete-text");

        public CheckoutPage(IWebDriver driver)
        {
            _driver = driver;
            _wait = new WebDriverWait(_driver, TimeSpan.FromSeconds(10));
        }

        public void NavigateToStepOne()
        {
            _driver.Navigate().GoToUrl("https://www.saucedemo.com/checkout-step-one.html");
        }

        public void EnterCheckoutInformation(string firstName, string lastName, string postalCode)
        {
            if (firstName != null)
                _wait.Until(ExpectedConditions.ElementIsVisible(FirstNameInput)).SendKeys(firstName);
            if (lastName != null)
                _wait.Until(ExpectedConditions.ElementIsVisible(LastNameInput)).SendKeys(lastName);
            if (postalCode != null)
                _wait.Until(ExpectedConditions.ElementIsVisible(PostalCodeInput)).SendKeys(postalCode);
        }

        public void ClickContinue()
        {
            _wait.Until(ExpectedConditions.ElementToBeClickable(ContinueButton)).Click();
        }

        public string GetErrorMessage()
        {
            return _wait.Until(ExpectedConditions.ElementIsVisible(ErrorMessage)).Text;
        }

        public string GetItemTotalText()
        {
            return _wait.Until(ExpectedConditions.ElementIsVisible(ItemTotalLabel)).Text;
        }

        public string GetTaxText()
        {
            return _wait.Until(ExpectedConditions.ElementIsVisible(TaxLabel)).Text;
        }

        public string GetTotalText()
        {
            return _wait.Until(ExpectedConditions.ElementIsVisible(TotalLabel)).Text;
        }

        public void ClickFinish()
        {
            _wait.Until(ExpectedConditions.ElementToBeClickable(FinishButton)).Click();
        }

        public string GetCompleteHeader()
        {
            return _wait.Until(ExpectedConditions.ElementIsVisible(CompleteHeader)).Text;
        }
    }

    [TestFixture]
    public class CheckoutExtendedTests
    {
        private IWebDriver _driver;
        private CheckoutPage _checkoutPage;

        [SetUp]
        public void SetUp()
        {
            // Note: Instantiate your WebDriver here (e.g., new ChromeDriver())
            // For demonstration purposes, assuming driver is initialized appropriately.
            // _driver = new ChromeDriver();
            // ...
        }

        [Test]
        public void TestCheckoutValidationErrors()
        {
            _checkoutPage = new CheckoutPage(_driver);
            _checkoutPage.NavigateToStepOne();

            _checkoutPage.EnterCheckoutInformation("", "Doe", "12345");
            _checkoutPage.ClickContinue();
            Assert.AreEqual("Error: First Name is required", _checkoutPage.GetErrorMessage());

            _driver.Navigate().Refresh();
            _checkoutPage.EnterCheckoutInformation("John", "", "12345");
            _checkoutPage.ClickContinue();
            Assert.AreEqual("Error: Last Name is required", _checkoutPage.GetErrorMessage());

            _driver.Navigate().Refresh();
            _checkoutPage.EnterCheckoutInformation("John", "Doe", "");
            _checkoutPage.ClickContinue();
            Assert.AreEqual("Error: Postal Code is required", _checkoutPage.GetErrorMessage());
        }

        [Test]
        public void TestCheckoutCalculationsAndCompletion()
        {
            _checkoutPage = new CheckoutPage(_driver);
            _checkoutPage.NavigateToStepOne();
            _checkoutPage.EnterCheckoutInformation("John", "Doe", "12345");
            _checkoutPage.ClickContinue();

            string itemTotal = _checkoutPage.GetItemTotalText();
            string tax = _checkoutPage.GetTaxText();
            string total = _checkoutPage.GetTotalText();

            StringAssert.Contains("Item total: $29.99", itemTotal);
            StringAssert.Contains("Tax: $2.40", tax);
            StringAssert.Contains("Total: $32.39", total);

            _checkoutPage.ClickFinish();
            string completeHeader = _checkoutPage.GetCompleteHeader();
            Assert.AreEqual("Thank you for your order!", completeHeader);
        }

        [TearDown]
        public void TearDown()
        {
            _driver?.Quit();
            _driver?.Dispose();
        }
    }
}
```
