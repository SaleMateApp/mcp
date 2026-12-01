---
name: shoppable-photos
description: Make SaleMate product photos with Shoppable Photos, and four-photo carousels with Carousel, with fixed prices, progress reports and safe retries.
---

# Shoppable Photos and Carousel

## Which tool

- A **carousel** or **photo slideshow** (four photos for a TikTok or Instagram photo post that tell one story, with words for each): use `shoppable_carousel`.
- **One photo** in a chosen style: use `shoppable_photos`. Its `tiktok-carousel` preset makes a single collage cover image, not a carousel.

## Carousel (`shoppable_carousel`)

1. Collect one to nine JPEG/PNG/WebP product images; a screenshot of the product's listing works best. Supply at most one main `asset_id`, `upload_id` or `url`; more images go in `reference_urls`. Upload chat attachments with `create_upload` first.
2. Ask which model makes the photos: `rivo-image` (20 credits for all four), `gpt-image-2` or `seedream-5.5` (80 credits for all four). Optional: `aspect_ratio` `3:4` (default) or `9:16`, and `notes` (up to 300 characters) to steer the story.
3. Call `estimate_cost` for `shoppable_carousel`, tell the user the price, then start it once with `max_credits`.
4. It takes about three minutes. Keep the returned `job_id` with backend `carousel` and call `wait_for_job`. Each answer has `progress`: pass `progress.message` on to the user (writing the story, choosing the person, starting the photos, then photos ready out of four).
5. When it is `succeeded`, give the user each photo's `link` with its words from `result.slides`. The words are not drawn into the photos: the user can open `result.open_url` to download the slides with the words set. To change the words first, call `shoppable_carousel` with `action: "set_words"`, `carousel_id` and the lines of all four photos (free).
6. A photo that fails is refunded and named in the answer; the user can make it again on salemate.app.

## One photo (`shoppable_photos`)

1. Choose the user's preset: `single-image`, `tiktok-carousel` (one collage cover image), `bottom-of-funnel`, `lifestyle-ad`, `comparison`.
2. Collect 1–8 JPEG/PNG/WebP product images. Supply at most one main `asset_id`, `upload_id` or `url`; additional images go in `reference_urls`. Accept optional instructions in `prompt` and one of `1:1`, `4:5`, `9:16`, `16:9` as `aspect_ratio`.
3. Call `estimate_cost` for `shoppable_photos` with those exact inputs. The checked-in product contract is 20 credits per generation; use the returned estimate. Submit the requested generation with `max_credits`.
4. Call the product tool once, retain the returned `job_id` and backend `shoppable_photos`, and poll only with `get_job` or bounded `wait_for_job`. Do not route this preset through generic `generate_image`.

Retry uncertain submissions only with the original unchanged inputs. Never create a new take ID to bypass `unknown`, a changed price or a credit ceiling. An explicitly requested additional result uses `new_take: true` and one fresh `take_id`, preserved on retries. Cancellation is not exposed for these products. Report completion only when the MCP returns durable output and settled billing.
