# dutch-holidays

Dutch holiday definitions for the Emacs calendar. This package provides holiday lists for use with Emacs's calendar holiday support:

- `holiday-dutch-holidays`: All Dutch holidays and special days.
- `holiday-dutch-official-holidays`: Statutory public holidays.
- `holiday-dutch-special-days`: Cultural and informal observance days.

This package is an improved version of the unmaintained [netherlands-holiday](https://github.com/abo-abo/netherlands-holidays) package.

## Included Holidays

### Official Public Holidays

Official Dutch public holidays defined in the [Algemene termijnenwet](https://wetten.overheid.nl/BWBR0002448) (1964):

- **Nieuwjaarsdag** (New Year's Day)
- **Goede Vrijdag** (Good Friday)
- **Eerste Paasdag** (Easter Sunday)
- **Tweede Paasdag** (Easter Monday)
- **Koningsdag** (King's Day — celebrated on 27 April, or 26 April if the 27th falls on a Sunday; valid from 2014 onwards)
- **Bevrijdingsdag** (Liberation Day — 5 May)
- **Hemelvaartsdag** (Ascension Day)
- **Eerste Pinksterdag** (Pentecost)
- **Tweede Pinksterdag** (Whit Monday)
- **Eerste Kerstdag** (Christmas Day — 25 December)
- **Tweede Kerstdag** (Boxing Day — 26 December)

### Special Days

Cultural and informal observance days that are not statutory public holidays:

- **Carnaval** (Sunday, Monday, and Tuesday before Ash Wednesday)
- **Nationale Dodenherdenking** (Remembrance of the Dead — 4 May)
- **Moederdag** (Mother's Day — second Sunday in May)
- **Vaderdag** (Father's Day — third Sunday in June)
- **Sinterklaasavond** (Saint Nicholas Eve — 5 December)

## Installation and Setup

Place `dutch-holidays.el` somewhere in your Emacs `load-path`, or add the repository directory to `load-path`:

```elisp
(add-to-list 'load-path "/path/to/dutch-holidays")
(require 'dutch-holidays)

;; Use all Dutch holidays (official public holidays + special days):
(setq calendar-holidays holiday-dutch-holidays)

;; Or append all Dutch holidays to your existing calendar holidays:
(setq calendar-holidays (append calendar-holidays holiday-dutch-holidays))

;; Or use only official public holidays:
(setq calendar-holidays (append calendar-holidays holiday-dutch-official-holidays))
```
