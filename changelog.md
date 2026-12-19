### Changelog

#### **1.3.2** – 14 December 2026

* **Fixed:** Voice samples on the Voice tab did not play for newer voices. Samples now load from the new Google Cloud documentation address, and a note is shown when a voice has no sample.
* **Fixed:** PHP 8.2 "Creation of dynamic property" deprecation notice on the front end when Assignments are used.

#### **1.3.1** – 13 December 2026

* **WordPress 7.2:** Tested and compatible with WordPress 7.2.
* **jQuery 4 readiness:** Replaced jQuery APIs removed in jQuery 4 (`$.isArray`, `$.trim`, `$.isFunction`, `$.type`) in the bundled DataTables, Chosen, UIkit and PeriodPicker scripts, so the settings page keeps working when WordPress moves to jQuery 4.
* **PHP 8.4+:** Fixed implicitly nullable parameter deprecation notices.
* **Google Cloud Text-to-Speech:** Library updated to version 1.12.2. Unused dependencies (gRPC, long-running operations, UUID) were removed, so the plugin archive is about half the size.
* **Improved:** The plugin now connects to Google Text-to-Speech over REST on every host.
* **PHP 8.2:** Minimum required PHP version raised to 8.2, as required by the updated Google Cloud libraries.

#### **1.3.0** – 7 July 2026

* **WordPress 7.0:** Tested and compatible with WordPress 7.0.
* **Fixed:** "Translation loading triggered too early" notice on WordPress 6.7+.
* **Fixed:** Elementor widget not registering on recent Elementor versions (updated to the current registration API).
* **Fixed:** New Google voices (Chirp3 HD and others) now display their real voice type instead of "unknown".
* **Fixed:** Audio generation failing with an SSL certificate error on local or self-signed environments.
* **Fixed:** PHP 8.1 "Automatic conversion of false to array" notice on the Assignments tab.
* **Improved:** Clearer error message when the post content cannot be read (for example, sites behind HTTP authentication or a firewall).
* **Security:** Added capability checks to admin actions, escaped output, and sanitized inputs and settings.
* **Performance:** Reuse the Text-to-Speech connection for multi-part audio and cache environment checks to speed up the settings page.

#### **1.2.0** – 23 August 2024

* **Google Cloud Text-to-Speech:** Library updated to version 1.8.5 for improved performance and stability.
* **PHP Compatibility:** Minimum required PHP version raised to 8.1 to ensure better security and functionality.
* **WordPress Support:** Minimum WordPress version increased to 6.0 to maintain compatibility with the latest platform features.
* **WordPress 6.6 Compatibility:** Enhanced compatibility with WordPress version 6.6 for a smoother user experience.

#### **1.1.8** – 12 May 2024

+ Improved compatibility with WordPress 6.5
+ The minimum PHP version increased to 7.4

---

#### **1.1.7** – 23 March 2023

+ Fixed "Fail to push limit" error

---

#### **1.1.6** – 11 March 2023

+ Fixed voices list issue

---

#### **1.1.5** – 9 September 2021

+ Fixed Fatal Error on plugin activation

---

#### **1.1.4** – 9 September 2021

+ Improved compatibility with PHP 8

---

#### **1.1.3** – 13 July 2021

+ Improved compatibility with WordPress 5.8
+ Added Punjabi (India) language and 8 voices

---

#### **1.1.2** - 29 May 2021

+ Added Malay (Malaysia) language and 4 voices
+ Added Dutch (Belgium) language and 4 voices

---

#### **1.1.1** - 9 April 2021

+ Added Unites States Spanish (Hispanoamericano) language and 6 voice
+ Added Catalan (Spain) language and 1 standard female voice
+ Added Afrikaans (South Africa) language and 1 standard female voice
+ Added Bulgarian (Български) language and 1 standard female voice
+ Added Latvian (Latvietis) language and 1 standard male voice
+ Added Serbian (Cрпски) language and 1 standard female voice
+ Added Icelandic (Íslensk) language and 1 standard female voice

---

#### **1.1.0** - 5 March 2021

+ Improved compatibility with WordPress 5.7
+ Upgraded firebase/php-jwt (v5.2.0 => v5.2.1)
+ Upgraded guzzlehttp/psr7 (1.6.1 => 1.7.0)
+ Upgraded guzzlehttp/promises (v1.3.1 => 1.4.0)
+ Upgraded grpc/grpc (1.30.0 => 1.36.0)
+ Upgraded google/protobuf (v3.13.0 => v3.15.5)
+ Upgraded guzzlehttp/guzzle (7.1.0 => 7.2.0)
+ Upgraded google/auth (v1.13.0 => v1.15.0)
+ Upgraded google/gax (1.4.0 => 1.7.0)
+ Upgraded google/cloud-text-to-speech (v1.2.0 => v1.2.4)

---

#### **1.0.6** - 6 February 2021

+ Added loading audio metadata

---

#### **1.0.5** – 6 January 2021

+ Added Romanian language (ro-RO) and 1 voices for it

---

#### **1.0.4** – 3 December 2020

+ Improved compatibility with WordPress 5.6

---

#### **1.0.3** – 25 September 2020

+ Updated Google Cloud text-to-speech libraries up to 1.2

---

#### **1.0.2** – 13 August 2020

+ Added new language Yue Chinese (yue-HK) and 4 voices for it

---

#### **1.0.1** – 7 August 2020

+ Minor code improvements

---

#### **1.0.0** – 17 July 2020

+ Initial release
