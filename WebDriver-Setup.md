## Update Webdrivers

To run Selenium tests, we need to download correct drivers for browser and place them in projects `/lib` directory

### Chrome
1. Check your browser version: Help -> About Google Chrome

![Chrome for Testing](https://github.com/JanisDzalbe/selenium_java/blob/main/img/drivers/chrome_version.png)
So in this case the version is **158**.0.8127.37 and any chromedriver with version **158** will work.

2. Go to [Chrome for Testing](https://googlechromelabs.github.io/chrome-for-testing/)

![Chrome for Testing](https://github.com/JanisDzalbe/selenium_java/blob/main/img/drivers/chrome_for_testing.png)

3. Select version that matches your OS and browser version
4. If the version is not listed, go to [Chrome for Testing asset JSON list](https://googlechromelabs.github.io/chrome-for-testing/known-good-versions-with-downloads.json) and find your version there
5. After download has completed, extract executable from the archive and copy to projects `/lib` directory (overwrite existing file if needed)

### Chrome Troubleshooting
#### Version mismatch
If error is states that driver does not support Chrome version.

![Chrome driver error](https://github.com/JanisDzalbe/cucumber_java/blob/main/img/drivers/chromedriver_version_error.png)

1. Check what version the driver is for by opening it in terminal (e.g.  cmd)

![Chrome for Testing](https://github.com/JanisDzalbe/selenium_java/blob/main/img/drivers/chromedriver_cmd.png)

2. Download new version of the driver according to steps above

#### Mac error when trying to open chromedriver
Error: `"chromedriver" cannot be opened because the developer cannot be verified"`

![Mac error](https://github.com/JanisDzalbe/cucumber_java/blob/main/img/drivers/mac_error.png)

1. Open terminal
2. Go into the "project folder"/lib"
E.g., if you cloned project to /Users/username/code/selenium_java, do:
`cd /Users/username/code/selenium_java/lib`
3. Then execute:
`xattr -d com.apple.quarantine chromedriver`
(this will remove extended attribute "com.apple.quarantine" from chromedriver file)


### Other browsers
1. Go to [Download the driver Selenium page](https://www.selenium.dev/documentation/webdriver/troubleshooting/errors/driver_location/#download-the-driver)
2. Select Browser
3. From the opened page select version that matches your OS and browser version
4. After download has completed, extract executable from the archive and copy to projects `/lib` directory (overwrite existing file if needed)