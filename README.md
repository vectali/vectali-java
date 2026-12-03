<a href="https://vectali.com">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/vectali/.github/main/assets/vectali-logo-dark.svg#gh-dark-mode-only">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/vectali/.github/main/assets/vectali-logo-light.svg#gh-light-mode-only">
    <img alt="Vectali" width="240" src="https://raw.githubusercontent.com/vectali/.github/main/assets/vectali-logo-light.svg">
  </picture>
</a>

# Vectali Java SDK

Official Java client for converting raster artwork to clean SVG, PDF, EPS, and DXF vectors. Requires Java 11+ and uses only the standard library.

[Documentation](https://vectali.com/docs/) · [Code Examples](https://vectali.com/docs/code-examples/) · [API Keys](https://app.vectali.com/api) · [Pricing](https://vectali.com/pricing/#api)

## Install

Add the Maven Central artifact to your project.

```xml
<dependency>
    <groupId>com.vectali</groupId>
    <artifactId>vectali-java</artifactId>
    <version>0.4.1</version>
</dependency>
```

> Every Vectali account includes **3 free hosted API trial conversions** so you can test end-to-end before choosing a plan.

## Quickstart

```java
import com.vectali.client.VectaliClient;
import java.nio.file.Files;
import java.nio.file.Path;

class Example {
    public static void main(String[] args) throws Exception {
        var client = new VectaliClient(System.getenv("VECTALI_API_KEY"));
        var result = client.convert(Path.of("logo.png"));

        Files.writeString(Path.of("logo.svg"), result.svg());
        Files.write(Path.of("logo.pdf"), client.download(result.conversionId(), "pdf"));
    }
}
```

## Key Methods

- `client.convert(...)` accepts `Path`, `byte[]`, or `InputStream` (borrowed streams remain open), with optional filename and `idempotencyKey` overloads.
- `client.download(conversionId, format)` returns in-memory `byte[]` for `"svg"`, `"pdf"`, `"eps"`, or `"dxf"`.
- `client.getAllowance()` and `client.health()` inspect credits and public API status.
- Optional constructors configure custom base URL and timeout. Failures throw `ApiException` with HTTP status and response headers.

## Limits & Billing

| Limit | Value |
| --- | --- |
| Input formats | PNG, JPG, GIF, BMP, WebP |
| Output formats | SVG, PDF, EPS, DXF |
| Max file size | 10 MiB |
| Max resolution | 4,000,000 pixels (4096 px max per side) |
| Billing | 3 free hosted trial conversions included; 1 credit per successful conversion, downloads are free |

- **Idempotent retries:** Every conversion accepts an `Idempotency-Key` (auto-generated UUID v4 if omitted). Reuse the same key and image bytes after an uncertain network error to avoid double-charging.
- **No automatic retries:** Failed requests raise a structured error with HTTP status, `X-Vectali-Request-Id`, and `Retry-After`.
- **Server-side only:** Keep `VECTALI_API_KEY` in server environment variables, never in browser code, prompts, or Git.
- **Safe transport defaults:** 260-second timeout, redirects disabled, and cookies ignored.

---

Apache-2.0 · Source & tests in [vectali/api-tooling](https://github.com/vectali/api-tooling) (`v0.4.1`).
