# Zed Attack Proxy

1. What are the three common stages of the Penetration Testing process and what tasks are performed at each one?

* Explore – The tester attempts to learn about the system being tested. This includes trying to determine what software is in use, what endpoints exist, what patches are installed, etc. It also includes searching the site for hidden content, known vulnerabilities, and other indications of weakness.
Attack – The tester attempts to exploit the known or suspected vulnerabilities to prove they exist.
Report – The tester reports back the results of their testing, including the vulnerabilities, how they exploited them and how difficult the exploits were, and the severity of the exploitation.

2. Explain a “main-in-the-middle proxy” in non-technical terms.

* It is like being on the phone with someone and another person. secretly taps in on the call to listen in on the. conversation.

3. What are the 2 spiders available for use in ZAP?

* Traditional spider, AJAX spider.

4. What situations are they best suited for?

* The traditional spider which discovers links by examining the HTML in responses from the web application. This spider is fast, but it is not always effective when exploring an AJAX web application that generates links using JavaScript. The AJAX spider explores the web application by invoking browsers which then follow the links that have been generated. The AJAX spider is slower than the traditional spider and requires additional configuration for use in a “headless” environment.

[ZAP](https://www.zaproxy.org/getting-started/)

