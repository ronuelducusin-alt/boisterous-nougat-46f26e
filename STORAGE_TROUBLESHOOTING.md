# STORAGE SAVE FIX

## IMPORTANT ABOUT THE 1 GB NUMBER

On the Supabase Free plan:

- **1 GB** = total Storage quota for the entire project.
- **50 MB** = maximum upload size for one individual file.

This package therefore sets `game-recordings` to **50 MB per file**, the Free-plan maximum.

The game recordings are compressed and should normally be only a few MB each.

## IF YOUR BUCKET ALREADY EXISTS

Run this file in Supabase SQL Editor:

`supabase/REPAIR_STORAGE.sql`

Then check:

Supabase → Storage → game-recordings

The bucket should show a 50 MB file limit.

## WHY THE BUCKET COULD BE EMPTY

A recording is uploaded only after the game ends.

If the learner:
- closes the tab,
- presses Home/Exit before the round ends,
- denies camera/microphone,
- or the upload fails,

there will be no saved file.

This build also fixes a MIME-type issue that could cause WebM uploads to be rejected when the browser reports a type such as:

`video/webm;codecs=vp8,opus`

The upload is now normalized to:

`video/webm`

before it is sent to Supabase.

## TEST YOUR BACKEND

After deploying this version, open:

`https://YOUR-NETLIFY-SITE.netlify.app/.netlify/functions/storage-health`

A working setup should return JSON containing:

`"ok": true`

and details for the `game-recordings` bucket.

If you get:

`"ok": false`

the response will contain a more specific message.

## TEST A REAL RECORDING

1. Enter a test learner name.
2. Allow camera + microphone.
3. Finish the full game until the Game Over screen appears.
4. Wait for the save message.
5. Check:
   Supabase → Storage → game-recordings → attempts
6. Also check:
   Supabase → Table Editor → game_results

Do not exit the game before Game Over when testing.
