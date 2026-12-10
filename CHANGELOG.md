# Changelog

All notable changes to the NuGet package `VNS.MultiLanguageTextbox`. Versions follow Umbraco's: `18.3.2` is for
Umbraco 18.3.2 and newer 18.x, and a fourth number is a fix of the package for the same Umbraco.

## 18.4.0 (2026-12-10)

- For Umbraco 18.4.0 and newer 18.x: `[18.4.0, 19.0.0)`.

- The editor's custom element is now named `vns-multilanguagetextbox-property-editor-ui`, as the package manifest's
  `elementName` says. It was `vns-umbraco-property-editors-multilanguagetextbox-property-editor-ui`. The aliases are
  the same, so data types and content are not affected.

## 18.3.2 (2026-11-20)

- For Umbraco 18.3.2 and newer 18.x: `[18.3.2, 19.0.0)`.

## 18.3.0.1 (2026-11-20)

- Docs: `/App_Plugins/VNS.MultiLanguageTextbox` is the URL, not a folder. In development the files are served from
  the NuGet package cache, on a server from `<publish folder>/wwwroot/App_Plugins/VNS.MultiLanguageTextbox`.

## 18.3.0 (2026-11-20)

- For Umbraco 18.3.0 and newer 18.x: `[18.3.0, 19.0.0)`.

## 18.0.0.1 (2026-11-20)

- The package has no assembly any more. A `VNS.MultiLanguageTextbox.dll` left in a publish folder after the package
  was removed kept Umbraco from starting (`FileNotFoundException`).

## 18.0.0 (2026-11-20)

- For Umbraco 18. Umbraco 17 is no longer supported.
