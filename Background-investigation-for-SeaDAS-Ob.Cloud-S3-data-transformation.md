1️⃣ What exactly are “search results” in your SeaDAS flow?

Write this down explicitly.

☐ Metadata only (JSON, CSV, XML)?

☐ A manifest of granule URLs?

☐ Actual data files downloaded as part of search?

☐ Mixed (metadata + optional download)?

👉 If it’s metadata only → direct write to S3 is trivial.
👉 If it includes data files → go to step 2.

2️⃣ What does OB.CLOUD actually return?

Take one real search result and inspect it.

Look for:

☐ https://… URLs

☐ s3://bucket/key

☐ Temporary signed URLs

☐ Any hint of internal S3 bucket names

This is critical.

s3:// → server-side copy might be possible

https:// only → streaming or download required

3️⃣ Where does the transfer logic live?

Be very honest here.

☐ SeaDAS desktop (user’s laptop)

☐ Harmony service/container (cloud)

☐ OCSSW backend (remote)

If it’s desktop:

Even “streaming” still uses the user’s network and credentials

No magic cloud shortcut exists

If it’s cloud-side:

Much more flexibility

S3-to-S3 becomes realistic

4️⃣ Credentials reality check

Answer these with facts, not assumptions.

☐ Who owns the destination S3 bucket? (user / project / NASA)

☐ How are credentials provided?

env vars?

config file?

IAM role?

☐ Are we allowed to touch credentials in SeaDAS?

⚠️ This often becomes the real blocker.

5️⃣ Size and cost implications

Pick one realistic dataset.

☐ Typical granule size?

☐ Typical number of granules?

☐ Total transfer size?

This informs whether:

Streaming is acceptable

Partial failure handling is required

Management expectations need adjusting

6️⃣ Decide what you can truthfully promise

When you report back, be precise:

✅ “We can upload search metadata directly to S3.”
✅ “We can stream data from OB.CLOUD URLs to S3 without writing to disk.”
⚠️ “We cannot avoid data transfer unless OB.CLOUD exposes S3-native access.”