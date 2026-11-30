# Changelog

Changes that reach users of FT8OK and FT4OK, newest first.

## 1.1 (2026-11-30)

- **More partner replies found in busy slots.** When the decoder misses a partner's reply, the app checks their frequency for the messages they could be sending. It used to skip that check whenever another station's reply to us was decoded within 60 Hz of the partner. It now skips only within 20 Hz, where a test on 1,373 recorded slots showed another station's reply could be mistaken for the partner's.

- **The app opens when the radio is plugged in.** FT8OK and FT4OK now appear in Android's "Open with" list when the IC-7300's USB cable is connected. Choosing one starts it and connects the radio with no extra USB permission prompt. Plugging the radio in while the app is already open goes to the running app instead of starting a second copy.
- **No more doubled rows in the feed.** A message is shown once per slot, even when a later decode pass finds it a few hertz away from the first. Separate messages from a DXpedition's several streams still all show.
- **Reports from the strongest copy of a signal.** Some stations transmit weak copies of their signal about 120 Hz from the main one. The row, its frequency and the report we send now come from the strongest copy. Every copy is removed before looking for weaker stations underneath.

## 1.0 (2026-11-15)

First public release.
