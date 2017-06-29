Screenshot tests run on CI using [Chrome WebDriver](https://sites.google.com/a/chromium.org/chromedriver/downloads). Each branch's stories are compared against their baseline to detect any regressions.

## Adding new tests

New tests are added automatically. When adding a new [story](https://storybook.js.org/basics/writing-stories/), push your changes to CI. If there are no other errors, CI will push a commit with the new screenshots to your branch.

## Updating tests

To update tests, delete the baseline image of the test you want to update and push your deletion. CI will add a commit with the updated image.

Baseline images are stored at [`/test/screenshot/images/baseline`](https://github.com/obartra/reflex/tree/master/test/screenshot/images/baseline)

## Running tests locally

Generated screenshots vary depending on which machine they run on. That's why it's important for CI to generate them. That way we can ensure any differences are related to changes on the content itself rather than cross platform issues.

If you choose to run your tests locally, do not commit them since they will cause CI to fail. You are encouraged to follow the instructions to Add or Update tests instead.

To run the tests locally you will need selenium server and chrome webdriver.

### Installing dependencies

#### On OSX

```bash
brew install selenium-server-standalone
brew install chromedriver
```

Make sure `selenium-server` is running before running the image comparison

#### On Ubuntu

You can follow [these instructions](https://gist.github.com/ziadoz/3e8ab7e944d02fe872c3454d17af31a5) to install Selenium and Chrome WebDriver.

They are more or less equivalent to:

```bash
sudo apt-get update
sudo apt-get install -y openjdk-8-jre-headless libxi6 libgconf-2-4
wget -N http://chromedriver.storage.googleapis.com/2.27/chromedriver_linux64.zip -P ~/
unzip ~/chromedriver_linux64.zip -d ~/
rm ~/chromedriver_linux64.zip
sudo mv -f ~/chromedriver .
sudo chmod +x ./chromedriver
wget https://selenium-release.storage.googleapis.com/2.44/selenium-server-standalone-2.44.0.jar
java -jar selenium-server-standalone-2.44.0.jar
```
This will add `chromedriver` to your current folder and download and start selenium server. 

### Usage

On a new process, you can now invoke:

```bash
yarn test:image -- --url http://localhost:9001/iframe.html
```