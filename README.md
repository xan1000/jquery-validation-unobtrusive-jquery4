# jQuery Validation Unobtrusive for jQuery 4

Add-on to jQuery Validation to enable unobtrusive validation options in data-* attributes.

This repository contains a modified version of Microsoft's jQuery Validation Unobtrusive library with compatibility fixes for jQuery 4.

The original project is available at:

- https://github.com/aspnet/jquery-validation-unobtrusive

At the time this repository was created, the original project had not received a release for several years and did not provide an officially released version with jQuery 4 compatibility. This repository exists to help developers continue using unobtrusive validation while upgrading applications to jQuery 4.

## Compatibility Fixes

The current changes include:

- Replaced `$.proxy()` with `Function.bind()`.
- Replaced `$.parseJSON()` with `JSON.parse()`.
- Replaced `$.isFunction()` with `typeof value === "function"`.

## Goal

The goal of this project is to provide a drop-in replacement for applications that use jQuery Validation Unobtrusive and need compatibility with jQuery 4.

## Relationship to the Original Project

This project is derived from Microsoft jQuery Validation Unobtrusive v4.0.0.

It is an independent project and is not affiliated with, endorsed by, or maintained by Microsoft.

## License

This project retains the original MIT licence from Microsoft jQuery Validation Unobtrusive.
