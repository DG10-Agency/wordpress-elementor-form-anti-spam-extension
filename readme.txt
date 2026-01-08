=== Elementor Form Anti Spam Shield ===
Contributors: DG10 Agency
Tags: elementor, form, spam, validation, honeypot, anti-spam, security, ai
Requires at least: 5.0
Tested up to: 6.7
Requires PHP: 7.2
Stable tag: 1.1.0
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Advanced form validation and spam protection for Elementor Pro forms with AI-powered spam detection.

== Description ==

Elementor Form Anti Spam Shield provides advanced anti-spam protection for Elementor forms with intelligent validation, honeypot fields, and customizable settings. It operates in two modes: Pro Mode for server-side validation (requires Elementor Pro) and Lite Mode for client-side checks.

**Features**

*   **Advanced Field Validation**: Validates phone numbers, emails, and names with custom rules.
*   **Intelligent Spam Detection**: Includes honeypot fields, time-based validation, and spam keyword filtering.
*   **AI-Powered Protection**: Integrates with DeepSeek and Google Gemini AI for advanced spam analysis (Pro feature).
*   **Geographic Blocking**: Block or allow submissions from specific countries (Pro feature).
*   **Time-Based Rules**: Set business hours, weekends, and holiday modes for form availability (Pro feature).
*   **Dual Mode**: automatically detects Elementor Pro for server-side validation or falls back to client-side Lite mode for Elementor Free.

== Installation ==

1.  Upload the plugin files to the `/wp-content/plugins/dg10-elementor-form-anti-spam` directory, or install the plugin through the WordPress plugins screen directly.
2.  Activate the plugin through the 'Plugins' screen in WordPress.
3.  Navigate to **Settings > DG10 Anti-Spam** to configure the plugin.

== Frequently Asked Questions ==

= Does this work with Elementor Free? =
Yes, the plugin runs in "Lite Mode" for Elementor Free users, providing client-side validation features like Honeypot and Time checks. Server-side validation requires Elementor Pro.

= How does the AI spam detection work? =
You can enable DeepSeek or Google Gemini AI in the settings. You will need to provide your own API key. The plugin sends anonymized form data to the AI to analyze for spam patterns.

= Why isn't Geographic Blocking working for some IPs? =
The plugin uses a lightweight local method for IP detection. For maximum accuracy, ensure your server has the PHP GeoIP extension installed. Without it, the plugin uses a fallback method that covers major IP ranges but is not exhaustive.

== Changelog ==

= 1.1.0 =
*   Fixed: Race condition in Elementor frontend submission where validation could be skipped.
*   Improved: AI Spam Detection logic for Gemini 1.5/2.0 compatibility.
*   Improved: Hardcoded spam keyword list robustness.
*   Fixed: Recursive field extraction for complex Elementor forms.

= 1.0.0 =
*   Initial release.
