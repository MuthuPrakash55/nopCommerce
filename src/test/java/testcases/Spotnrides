import org.openqa.selenium.*;
import org.openqa.selenium.chrome.ChromeDriver;
import org.openqa.selenium.chrome.ChromeOptions;

import java.io.File;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.Paths;
import java.nio.file.StandardCopyOption;
import java.util.ArrayList;
import java.util.List;
import java.util.regex.Pattern;

/**
 * Basic QA checks for https://www.spotnrides.com/
 * - Image alt text, broken images, staging/external image hosts
 * - Links with "#" href or no accessible name
 * - Meta tags (title, viewport, description, og:image)
 * - Mobile responsiveness: horizontal overflow + screenshots at several widths
 *
 * Requires: Java 11+, Selenium 4.x (selenium-java), Chrome installed.
 * Selenium Manager downloads the matching chromedriver automatically.
 *
 * Maven:
 *   <dependency>
 *     <groupId>org.seleniumhq.selenium</groupId>
 *     <artifactId>selenium-java</artifactId>
 *     <version>4.25.0</version>
 *   </dependency>
 */
public class SpotnRidesChecker {

    static final String URL = "https://www.spotnrides.com/";
    static final String HOST = "spotnrides.com";
    static final Path OUT_DIR = Paths.get("qa-output");

    // name, width, height
    static final Object[][] VIEWPORTS = {
            {"mobile-320", 320, 640},
            {"mobile-375", 375, 812},
            {"mobile-414", 414, 896},
            {"tablet-768", 768, 1024},
            {"laptop-1024", 1024, 768},
            {"desktop-1440", 1440, 900}
    };

    static final Pattern GENERIC_ALT = Pattern.compile("(?i)^(service|image|img|photo|picture|icon)\\s*\\d*$");

    static final List<String> report = new ArrayList<>();

    public static void main(String[] args) throws Exception {
        Files.createDirectories(OUT_DIR);

        ChromeOptions options = new ChromeOptions();
        options.addArguments("--headless=new", "--disable-gpu", "--hide-scrollbars");
        WebDriver driver = new ChromeDriver(options);
        JavascriptExecutor js = (JavascriptExecutor) driver;

        try {
            driver.manage().window().setSize(new Dimension(1440, 900));
            driver.get(URL);
            Thread.sleep(2000);

            scrollToBottom(driver, js); // triggers lazy-loaded images

            checkMeta(driver, js);
            checkImages(driver);
            checkLinks(driver);
            checkResponsive(driver, js);
        } finally {
            driver.quit();
        }

        printAndSaveReport();
    }

    // ---------- Meta ----------
    static void checkMeta(WebDriver driver, JavascriptExecutor js) {
        section("META / SEO");
        String title = driver.getTitle();
        log("Title: " + title + " (" + title.length() + " chars)");
        if (title.length() > 60) warn("Title is longer than 60 characters");
        if (title.matches(".*\\bAI enabled\\b.*")) warn("Title has \"AI enabled\" - should be \"AI-enabled\"");

        String viewport = metaContent(driver, "meta[name='viewport']");
        if (viewport == null) fail("Missing viewport meta tag");
        else log("Viewport: " + viewport);

        String desc = metaContent(driver, "meta[name='description']");
        if (desc == null || desc.isBlank()) fail("Missing meta description");
        else log("Meta description length: " + desc.length());

        String ogImage = metaContent(driver, "meta[property='og:image']");
        if (ogImage == null) {
            fail("Missing og:image");
        } else {
            log("og:image: " + ogImage);
            if (!ogImage.startsWith("http")) fail("og:image is not an absolute URL: " + ogImage);
        }

        String ogTitle = metaContent(driver, "meta[property='og:title']");
        if (ogTitle != null && !ogTitle.equals(title)) {
            warn("og:title differs from <title>: \"" + ogTitle + "\"");
        }
    }

    static String metaContent(WebDriver driver, String css) {
        List<WebElement> els = driver.findElements(By.cssSelector(css));
        return els.isEmpty() ? null : els.get(0).getAttribute("content");
    }

    // ---------- Images ----------
    static void checkImages(WebDriver driver) {
        section("IMAGES (alt text, broken, hosts)");
        List<WebElement> images = driver.findElements(By.tagName("img"));
        log("Total images: " + images.size());

        for (WebElement img : images) {
            String src = nz(img.getAttribute("src"));
            String alt = img.getAttribute("alt");
            String label = shorten(src);

            if (src.isEmpty()) {
                fail("Image with empty src");
                continue;
            }
            if (alt == null) {
                fail("Missing alt attribute: " + label);
            } else if (alt.trim().isEmpty()) {
                info("Empty alt (ok only if decorative): " + label);
            } else if (GENERIC_ALT.matcher(alt.trim()).matches()) {
                warn("Generic/placeholder alt \"" + alt + "\": " + label);
            }

            if (src.contains("staging.")) warn("Image served from a staging host: " + label);
            else if (src.startsWith("http") && !src.contains(HOST) && !src.contains("ytimg.com")
                    && !src.contains("statcounter.com")) {
                warn("Image served from another domain: " + label);
            }

            Boolean broken = (Boolean) ((JavascriptExecutor) driver).executeScript(
                    "return arguments[0].complete && arguments[0].naturalWidth === 0;", img);
            if (Boolean.TRUE.equals(broken)) fail("Broken image: " + label);
        }

        // Same alt text reused on many different images
        java.util.Map<String, Integer> altCount = new java.util.HashMap<>();
        for (WebElement img : images) {
            String alt = nz(img.getAttribute("alt")).trim();
            if (!alt.isEmpty()) altCount.merge(alt, 1, Integer::sum);
        }
        altCount.forEach((alt, n) -> {
            if (n >= 3) warn("Alt text \"" + alt + "\" is used on " + n + " images");
        });
    }

    // ---------- Links ----------
    static void checkLinks(WebDriver driver) {
        section("LINKS");
        List<WebElement> links = driver.findElements(By.tagName("a"));
        log("Total links: " + links.size());

        for (WebElement a : links) {
            String href = nz(a.getAttribute("href"));
            String text = nz(a.getAttribute("textContent")).trim();
            String aria = nz(a.getAttribute("aria-label")).trim();
            String title = nz(a.getAttribute("title")).trim();

            boolean hasImgAlt = false;
            for (WebElement img : a.findElements(By.tagName("img"))) {
                if (!nz(img.getAttribute("alt")).trim().isEmpty()) hasImgAlt = true;
            }

            if (text.isEmpty() && aria.isEmpty() && title.isEmpty() && !hasImgAlt) {
                fail("Link with no accessible name: " + shorten(href));
            }
            if (text.startsWith("http")) {
                warn("Link text is a raw URL: " + shorten(text));
            }
            String dom = a.getDomAttribute("href");
            if ("#".equals(dom)) {
                info("Link with href=\"#\": \"" + shorten(text) + "\"");
            }
        }
    }

    // ---------- Responsive ----------
    static void checkResponsive(WebDriver driver, JavascriptExecutor js) throws Exception {
        section("RESPONSIVE (overflow + screenshots)");

        for (Object[] vp : VIEWPORTS) {
            String name = (String) vp[0];
            int w = (Integer) vp[1];
            int h = (Integer) vp[2];

            driver.manage().window().setSize(new Dimension(w, h));
            driver.navigate().refresh();
            Thread.sleep(2000);
            scrollToBottom(driver, js);

            long scrollW = (Long) js.executeScript("return document.documentElement.scrollWidth;");
            long clientW = (Long) js.executeScript("return document.documentElement.clientWidth;");
            log(name + ": viewport=" + clientW + "px, content width=" + scrollW + "px");

            if (scrollW > clientW + 1) {
                fail(name + ": horizontal scroll present (" + (scrollW - clientW) + "px overflow)");
                @SuppressWarnings("unchecked")
                List<String> offenders = (List<String>) js.executeScript(
                        "var out=[];var vw=document.documentElement.clientWidth;" +
                        "document.querySelectorAll('body *').forEach(function(e){" +
                        " var r=e.getBoundingClientRect();" +
                        " if(r.width>0 && r.right>vw+1 && out.length<8){" +
                        "  out.push(e.tagName.toLowerCase()+(e.className&&typeof e.className==='string'?'.'+e.className.trim().split(/\\s+/).join('.'):'')+' right='+Math.round(r.right));" +
                        " }});return out;");
                for (String o : offenders) info("   overflowing element: " + o);
            }

            // Tables wider than the viewport
            @SuppressWarnings("unchecked")
            List<String> wideTables = (List<String>) js.executeScript(
                    "var vw=document.documentElement.clientWidth;var out=[];" +
                    "document.querySelectorAll('table').forEach(function(t,i){" +
                    " if(t.getBoundingClientRect().width>vw+1) out.push('table #'+(i+1)+' width='+Math.round(t.getBoundingClientRect().width));" +
                    "});return out;");
            for (String t : wideTables) warn(name + ": " + t + " is wider than the viewport");

            // Small tap targets on touch-sized viewports
            if (w <= 768) {
                Long small = (Long) js.executeScript(
                        "var n=0;document.querySelectorAll('a,button').forEach(function(e){" +
                        " var r=e.getBoundingClientRect();" +
                        " if(r.width>0 && r.height>0 && (r.width<24||r.height<24)) n++;});return n;");
                if (small > 0) warn(name + ": " + small + " links/buttons smaller than 24x24px (tap targets)");
            }

            // Screenshot (full page via viewport height trick)
            long fullH = (Long) js.executeScript("return document.documentElement.scrollHeight;");
            driver.manage().window().setSize(new Dimension(w, (int) Math.min(fullH + 100, 16000)));
            Thread.sleep(500);
            File shot = ((TakesScreenshot) driver).getScreenshotAs(OutputType.FILE);
            Path dest = OUT_DIR.resolve(name + ".png");
            Files.copy(shot.toPath(), dest, StandardCopyOption.REPLACE_EXISTING);
            log("Saved screenshot: " + dest);
        }
    }

    // ---------- Helpers ----------
    static void scrollToBottom(WebDriver driver, JavascriptExecutor js) throws InterruptedException {
        long height = (Long) js.executeScript("return document.body.scrollHeight;");
        for (long y = 0; y < height; y += 600) {
            js.executeScript("window.scrollTo(0, arguments[0]);", y);
            Thread.sleep(120);
            height = (Long) js.executeScript("return document.body.scrollHeight;");
        }
        js.executeScript("window.scrollTo(0, 0);");
        Thread.sleep(300);
    }

    static String nz(String s) { return s == null ? "" : s; }

    static String shorten(String s) {
        return s.length() > 110 ? s.substring(0, 107) + "..." : s;
    }

    static void section(String title) { add("\n=== " + title + " ==="); }
    static void log(String m)  { add("[INFO] " + m); }
    static void info(String m) { add("[NOTE] " + m); }
    static void warn(String m) { add("[WARN] " + m); }
    static void fail(String m) { add("[FAIL] " + m); }

    static void add(String line) {
        System.out.println(line);
        report.add(line);
    }

    static void printAndSaveReport() throws Exception {
        long fails = report.stream().filter(l -> l.startsWith("[FAIL]")).count();
        long warns = report.stream().filter(l -> l.startsWith("[WARN]")).count();
        String summary = "\nSUMMARY: " + fails + " failures, " + warns + " warnings";
        System.out.println(summary);
        report.add(summary);
        Files.write(OUT_DIR.resolve("report.txt"), report);
        System.out.println("Report saved to " + OUT_DIR.resolve("report.txt"));
    }
}
