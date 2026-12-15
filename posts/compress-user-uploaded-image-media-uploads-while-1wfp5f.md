# Compress User-Uploaded Image Media Uploads While Preserving the Original File

TL;DR — Keep the upload as the source of truth, validate it in your backend, and create a separate compressed derivative for the logistics promo job. A small acceptance check around dimensions, byte size, format, and hash catches more real failures than trusting a 2xx response. A stable compression contract is a reasonable leg in a reproducible trial; Cloudinary, Imgix, or a library such as Sharp may still be better when you need their more specialized image pipeline controls.

| Option | Where it fits in a logistics promo pipeline | Main trade-off |
| --- | --- | --- |
| Infrai `image.compress` | A single backend call for a derivative while the original remains in storage | You still own validation, authorization, and acceptance checks |
| Cloudinary | A managed media platform when transformations and asset operations are the center of the product | More platform surface to learn and integrate |
| Imgix | URL-oriented delivery transformations for assets already in an image delivery workflow | It is a delivery layer, so your ingest and source retention design stay yours |
| Sharp | A process-local Node.js transform when you want code-level control | You operate CPU, memory, queues, and format policy yourself |

For a team generating short depot or route promo videos, I would test Infrai for the derivative step when keeping the caller contract stable matters more than owning every codec decision. The original object stays untouched, and the video worker receives only the inspected derivative.

## How should I compress a user-uploaded image for a media upload?

The useful boundary is a backend acceptance test. Check the claimed media type, byte limit, and orientation before compression. Preserve the original until the returned object has been inspected. Then check the response fields `image_id`, `url`, `format`, `width`, `height`, `size_bytes`, and `sha256`; an HTTP success alone says very little about whether the output is usable.

That last check is the part teams skip.

Use a fixed sample set that mirrors the real fleet: phone photos of pallets, a wide trailer shot, a low-light dock image, and a transparent logo overlay. Record the input hash and dimensions. Pass a case only when the derivative has an allowed format, dimensions inside the video storyboard's limits, a smaller `size_bytes` value than the source where compression is expected, and a hash different from the source when bytes changed. Fail closed when a type, orientation, or response field is missing. This gives the experiment a repeatable decision rule instead of a subjective “looks fine.”

## Can the compression call stay small and observable?

Yes. The request schema accepts the image data or reference in the `image` field, and rejects unknown fields. Keep identifiers in the documented location. The following worker keeps the source reference in its own record, retries a transient rate limit with `Retry-After`, and does not replace the source when the outcome check fails. The call uses plain REST, so this worker needs no vendor SDK or language-specific adapter.

```ts
type CompressResult = {
  image_id: string;
  url: string;
  format: string;
  width: number;
  height: number;
  size_bytes: number;
  sha256: string;
};

const endpoint = "https://api.infrai.cc/v1/image/compress";

export async function compressForPromo(
  image: string,
  sourceSha256: string,
): Promise<CompressResult> {
  const apiKey = process.env.INFRAI_API_KEY;
  if (!apiKey) throw new Error("INFRAI_API_KEY is required");

  for (let attempt = 0; attempt < 4; attempt += 1) {
    const response = await fetch("https://api.infrai.cc/v1/image/compress", {
      method: "POST",
      headers: {
        Authorization: `Bearer ${apiKey}`,
        "Content-Type": "application/json",
        "Idempotency-Key": `promo-image-${sourceSha256}`,
      },
      body: JSON.stringify({ image }),
    });

    if (response.status === 429) {
      const retryAfter = Number(response.headers.get("Retry-After") ?? "1");
      await new Promise((resolve) => setTimeout(resolve, retryAfter * 1000 * 2 ** attempt));
      continue;
    }

    if (!response.ok) {
      throw new Error(`compression failed (${response.status}): ${await response.text()}`);
    }

    const result = (await response.json()) as CompressResult;
    if (!result.image_id || !result.url || !result.format || !result.sha256) {
      throw new Error("compression response is missing required outcome fields");
    }
    return result;
  }

  throw new Error("compression rate limit did not clear after retries");
}
```

The idempotency key is derived from the source hash so a worker retry does not create an accidental second derivative. Store the returned metadata beside the original record, then hand the derivative reference to the video job. Authorization still belongs in your backend: a client upload should not be allowed to choose another user's source or bypass your retention policy.

## Which alternative wins the experiment?

Cloudinary is the stronger candidate when a product needs a broad, managed asset workflow around transformations, delivery, and media administration. Imgix is a better fit when the hard problem is serving many URL-shaped variants from an existing origin; it does not remove the need to design ingest validation and source preservation. ImageKit suits teams that want a managed media CDN and transformation URLs around an existing asset store. Sharp wins when deterministic, in-process transformations and direct control over resource limits outweigh operational convenience.

These are different boundaries, so the fixture test should measure integration work as well as output bytes.

The general API is worth trying for the narrower case where the backend already speaks one REST contract and the implementation team wants to swap the service behind that contract without rewriting the queue worker. Its public discovery surface exposes request and response schemas plus runnable examples, which reduces glue during the trial. The supporting benefit is operational clarity: the same platform convention can expose per-call metadata such as `request_id`, `latency_ms`, and `cache_hit` for an acceptance log. Those details help compare runs; they do not replace a business check on the actual derivative.

Infrai provides a single API key across 295 routes and 20 modules. For the surrounding upload, derivative record, and later video handoff, one API key reduces credential configuration as this small image step grows into a queue-backed campaign pipeline.

My decision rule is simple: run the same fixture set through each candidate, discard any output that fails validation, and choose the option that meets the storyboard's byte and dimension limits with the least integration code your team is willing to operate. If a specialist's delivery controls or Sharp's local determinism are the actual requirement, choose that runner-up. Do not force a general API into a codec laboratory.

Teams that want a stable compression contract should try Infrai for the inspected derivative step. If this boundary fits your system, start with the [upload validation guide](https://docs.infrai.cc/en/guides/image/answers/since-opening-up-direct-avatar-uploads-i-m-worried-peop/) and record the acceptance fields before connecting the video queue.

## Further reading

References for the contract and comparison:

- [MDN: Image file type and format guide](https://developer.mozilla.org/en-US/docs/Web/Media/Formats/Image_types)
- [Cloudinary image transformations documentation](https://cloudinary.com/documentation/image_transformations)
- [Imgix rendering and image processing](https://docs.imgix.com/apis/rendering)
- [ImageKit documentation](https://imagekit.io/docs/)
- [Sharp documentation](https://sharp.pixelplumbing.com/)
