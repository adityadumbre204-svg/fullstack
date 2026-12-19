# Case Study No. 10 – SEVAFORM – NGO VOLUNTEER REGISTRATION FORM WITH HTML5 VALIDATION

**Course:** Full Stack Development – I, ITM Skills University
**Topic:** Forms, Input Types, Labels, fieldset and legend, Validation Attributes

## Screenshots

> Open `index.html`, reproduce each state below, and save the screenshot into the `screenshots/` folder with the file name shown.

| State | File |
|---|---|
| Empty form | `screenshots/01-empty-form.png` |
| Invalid: mobile number | `screenshots/02-invalid-mobile.png` |
| Invalid: date of birth (under 18) | `screenshots/03-invalid-dob.png` |
| Invalid: hours | `screenshots/04-invalid-hours.png` |
| Invalid: consent unchecked | `screenshots/05-invalid-consent.png` |
| Valid submission and resulting URL | `screenshots/06-valid-submission.png` |

![Empty form](screenshots/01-empty-form.png)
![Invalid mobile](screenshots/02-invalid-mobile.png)
![Invalid DOB](screenshots/03-invalid-dob.png)
![Invalid hours](screenshots/04-invalid-hours.png)
![Invalid consent](screenshots/05-invalid-consent.png)
![Valid submission](screenshots/06-valid-submission.png)

## Tech Info

- **HTML5 forms** with `method="get"` and a local action (`index.html`)
- **Input types:** `text`, `email`, `tel`, `date`, `number`, `radio`, `checkbox`, plus `select` and `textarea`
- **Labels:** every control has an associated `<label>` (`for`/`id`, or the label wraps the control)
- **fieldset / legend:** "Personal details" and "Availability" fieldsets; nested fieldsets with legends for the radio and checkbox groups
- **Validation attributes:** `type`, `required`, `pattern`, `min`, `max`, `maxlength` (and `minlength`, `step`)
- A small script reads the submitted URL parameters and displays a confirmation record.

## Outcome

A fully validated registration form with a local confirmation view and keyboard-accessible controls.

## How to run

Open `index.html` in any browser (double-click). No server or build step is needed.

---

## Task 1 – Control choice and justification

| Field | Control | Justification |
|---|---|---|
| Full name | `input type="text"` + `required`, `minlength=2`, `maxlength=60`, `pattern` | Free text; the pattern blocks digits and symbols that cannot be in a name. |
| Email | `input type="email"` + `required` | The browser checks `name@domain` shape and shows an email keyboard on phones. |
| Mobile number | `input type="tel"` + `required`, `pattern="[6-9][0-9]{9}"`, `maxlength=10` | A phone number is not a quantity, so `number` is wrong (spinners, no leading-zero safety). `tel` gives a numeric keypad; the pattern enforces the rule. |
| Date of birth | `input type="date"` + `required`, `min`, `max` | Native date picker avoids format typos; `max` enforces age 18+, `min` blocks impossible dates. |
| City | `select` + `required` | One choice from a fixed list of 8; a dropdown saves space and prevents spelling variations. |
| Preferred days | `input type="radio"` (3) + `required` | Exactly one of three mutually exclusive answers (Saturday, Sunday, Both). |
| Languages known | `input type="checkbox"` group, same `name` | Multiple answers allowed. |
| Hours per month | `input type="number"` + `required`, `min=4`, `max=40`, `step=1` | A true numeric quantity with a range. |
| Motivation | `textarea` + `required`, `maxlength=300` | Multi-line text; `maxlength` enforces the 300-character limit. |
| Consent | `input type="checkbox"` + `required` | A yes/no agreement that must be ticked before submission. |

## Task 2 – Mobile pattern and date-of-birth max

**Mobile pattern:** `[6-9][0-9]{9}`

- `[6-9]` – first digit must be 6, 7, 8 or 9.
- `[0-9]{9}` – exactly nine more digits, giving 10 digits in total.
- The `pattern` attribute is matched against the whole value (implicitly anchored `^(?:…)$`), so 11-digit numbers or numbers with letters fail. `maxlength="10"` also stops extra typing.

**Date of birth `max`:** a volunteer must be at least 18 on the day of registration. With today as **15 December 2026**, the latest valid birth date is 15 December 2008, so `max="2008-12-15"`. `min="1940-01-01"` rejects impossible dates.

**Limitation of a fixed date:** HTML cannot calculate "today minus 18 years". The `max` value is hard-coded, so it becomes wrong as time passes. After 15 Dec 2026, a person born on 16 Dec 2008 turns 18 and is still rejected, and the file must be edited every day to stay exact. Fixing this properly needs JavaScript (setting `max` on page load) or server-side calculation, which the case study forbids on the page.

## Task 3 – One valid and four invalid submissions

Messages below are Google Chrome's standard wording. Other browsers word them differently, so **confirm in your own browser and attach the screenshots**.

| # | Test input | Field | Browser message (Chrome) |
|---|---|---|---|
| Valid | Asha Verma, asha@example.com, 9876543210, 2001-05-14, Bhopal, Both, Hindi + English, 12, short text, consent ticked | all | No message; form submits. |
| Invalid 1 | `5876543210` | Mobile | "Please match the requested format: 10 digits, starting with 6, 7, 8 or 9" (the `title` text is appended) |
| Invalid 2 | `2010-03-01` (age 16) | Date of birth | "Value must be 15-12-2008 or earlier." (shown in your date format) |
| Invalid 3 | `3` | Hours | "Value must be greater than or equal to 4." |
| Invalid 4 | consent left unticked | Consent | "Please check this box if you want to proceed." |

Extra edge cases to try: `abc@` in Email ("Please include an '@' in the email address…"), city left on "Choose your city" ("Please select an item in the list."), no radio chosen ("Please select one of these options."), empty name ("Please fill out this field.").

## Task 4 – Inspecting the URL after a GET submission

After a valid submission the browser navigates to:

```
index.html?fullname=Asha+Verma&email=asha%40example.com&mobile=9876543210&dob=2001-05-14&city=Bhopal&days=both&languages=Hindi&languages=English&hours=12&motivation=I+want+to+teach+reading.&consent=yes
```

How to read it:

- `?` starts the query string; `&` separates pairs.
- Each pair is `name=value`. The **name** is the control's `name` attribute (not its `id`).
- Spaces become `+`; special characters are percent-encoded (`@` becomes `%40`).
- Radio group: only the selected option's `value` is sent (`days=both`).
- Checkbox group: each ticked box sends its own pair with the same name (`languages=Hindi&languages=English`). Unticked boxes send nothing.
- The ticked consent box sends `consent=yes`; an unticked one is absent.
- Everything is visible in the address bar, browser history and server logs.

## Analytical Questions

**Q1. Why should the server still validate the data?**
Browser validation is a convenience, not security. Anyone can bypass it: disable or edit the HTML in developer tools, remove `required`, send a crafted request with `curl` or Postman, or use an old or non-compliant client. Only the server is under the NGO's control, so it must re-check every rule (age, mobile format, ranges, lengths) and also sanitise input against injection and XSS. Browser checks give fast feedback; server checks protect the data.

**Q2. Radio buttons vs checkboxes vs select for "preferred days"**

| Aspect | Radio buttons | Checkboxes | Select |
|---|---|---|---|
| Selections allowed | Exactly one | Zero or more | One (or many with `multiple`) |
| Visibility of options | All visible at once | All visible at once | Hidden until opened |
| Space used | More | More | Compact |
| Fit for "Saturday / Sunday / Both" | **Best**: three exclusive answers, "Both" is its own option | Works, but allows contradictory combos (Both + Saturday) and none | Acceptable but needs an extra tap |
| Validation | `required` on the group forces a choice | `required` applies per box, not "at least one" | `required` with an empty first option |

Radio buttons are chosen because the three answers are mutually exclusive and few enough to show at once.

**Q3. Why POST, not GET, in production?**
- GET puts personal data (name, mobile, email, date of birth) in the URL, where it is stored in browser history, server and proxy logs, and the Referer header, and can be shoulder-surfed or bookmarked.
- POST sends the data in the request body, not the URL.
- GET length is limited by URL size; POST has no practical limit for a 300-character message.
- GET is meant for safe, repeatable requests; a registration **creates** a record, which is POST's role. Refreshing or re-opening a GET link can resubmit the data.
- POST on its own is not encryption, so production must also use HTTPS.

## Files

```
sevaform/
├── index.html
├── style.css
├── README.md
└── screenshots/   (add your screenshots here)
```
