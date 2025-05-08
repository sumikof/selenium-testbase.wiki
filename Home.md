javaでかくなら
```java
package com.selenium.test.demo;

import org.junit.jupiter.api.AfterEach;
import org.junit.jupiter.api.BeforeAll;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.edge.EdgeDriver;
import org.openqa.selenium.edge.EdgeDriverService;
import org.openqa.selenium.edge.EdgeOptions;
import org.springframework.boot.test.context.SpringBootTest;

@SpringBootTest
class DemoApplicationTests {

	private WebDriver driver;

	@BeforeAll
	static void setUpBeforeAll() {
		System.setProperty(EdgeDriverService.EDGE_DRIVER_EXE_PROPERTY, "C:\\app\\edgedriver\\msedgedriver.exe");		
	}

	@BeforeEach
    void setUp(){
		EdgeOptions options = new EdgeOptions();
		options.addArguments("--headless");
		options.addArguments("-inprivate");
		options.addArguments("--edge-skip-compat-layer-relaunch");

		driver = new EdgeDriver(options);
	}

	@Test
	void サブタイトル表示_正常系() {
		driver.get("https://www.google.com/");
		System.out.println(driver.getPageSource());

	}
	
	@AfterEach
    void tearDown(){
		if(driver != null){
            driver.quit();
        }        
    }

}
```