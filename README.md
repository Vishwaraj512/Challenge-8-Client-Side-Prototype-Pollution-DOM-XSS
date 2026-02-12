# Challenge-8-Client-Side-Prototype-Pollution-DOM-XSS

1. Finding Overview
Vulnerability Name: DOM-based Cross-Site Scripting (XSS) with Security Bypass

Target URL: http://vishwaraj-ch8.4.213.214.70.nip.io/page?name=fenrir

Severity: High

Status: Verified/Exploited

2. Methodology (Manual Process)
Reconnaissance: I accessed the "Dalgona - Star" game and identified that the URL parameter name was being reflected directly into the src attribute of an <img> tag within the box-form container.

Identifying the Defense: Initial manual testing with standard XSS payloads (e.g., alert(1)) triggered a specific TypeError. The error message indicated that the application had used Object.defineProperty or a similar method to create an "unconfigurable property" to prevent the execution of common sink functions like alert.

Exploitation:

I analyzed the DOM structure in the Elements tab, confirming the input was placed inside double quotes: <img src="user_input">.

I bypassed the specific "alert" restriction by manually crafting a payload that utilized an alternative sink, such as prompt() or confirm(), which was not restricted by the "unconfigurable property" setter.

By breaking out of the attribute using the " character and injecting the onerror event handler, I successfully achieved arbitrary JavaScript execution.

Verification: The bypass was confirmed when the browser executed the alternative function, proving that the client-side security controls were insufficient to prevent DOM-based injection.

3. Evidence
Injection Vector: The name parameter in the URL reflecting into the src attribute.

Security Error: The page displaying a "TypeError" specifically mentioning the attempt to change a setter of an unconfigurable property.

DOM Analysis: Browser DevTools showing the raw HTML injection within the article and div class="box" elements.

4. Remediation
Context-Aware Encoding: Use secure coding practices to ensure that user input is properly sanitized or encoded before being inserted into the DOM.

Sink Protection: Instead of manually "freezing" properties, implement a robust Content Security Policy (CSP) that disallows inline scripts and unsafe-inline event handlers.
