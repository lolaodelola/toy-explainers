#  Accessibility Mode Explainer

**Authors:** Lola Odelola (Lola's Lab)
**Status:** Draft
**Date:** 2 March 2026

---

## Problem
Users who use assistive technologies, such as screen readers or braille devices, end up downloading more content than they need to access websites. Accessibility Mode is a way for web users to disable downloading large font files, images, and unncessary CSS and/or specify writing preferences.

## Goals
- Give web users the autonomy to control their web experiences.
- Allow websites to send less data when they can (reducing costs).
- Help website authors understand their user demographics, so they can better tailor the websites to specific groups of users.
- Allow Accessibility Mode to be set at the User Agent level so that it can be shared across sites and web users have a consistent experience.

## Non-goals
- Accessiblity Mode will not be shareable across devices.

## How it works
When a user activates Accessibility Mode with their preferred mode of screen-reader, keyboard, or eye-tracker, simple-language, website authors can check for this using a `prefers-access-mode` media query. The media query will take the following keywords `screen-reader`, `keyboard`, `eye-tracker`, `simple-language`, this will then allow the website author to disable images, fonts and CSS where needed to reduce load or present writing in simpler language. 

Website authors will also be able to learn more about the demographics of their users as they'll be better able to tailor their web experience.

Activating Accessiblity Mode will be considered as consent for website authors to further learn about users.

### Data collected

Once activated, Accessiblity Mode collects:

- **files downloaded**: Website authors will be able to see if certain files have corresponding network requests, indicating that they have or haven't been downloaded.
- **prefered mode**: Website authors will be able to infer how many users, and which users, use a specific preferred mode.
- **device information**: Based on the preferred mode, website authors will be able to infer which devices are being used to interact with their websites.

## Privacy and security

A privacy and security review is yet to be conducted.

