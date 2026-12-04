# Assignment 2.8 — Accessible Mentorship Application Form

## Form submission

The form uses `action="/mentorship-applications"` as its example destination
and `method="post"` to send application details in the request body.
This HTML-only project uses browser validation and has no working backend.

## Form controls

| Form field | HTML control | Why I selected it |
|---|---|---|
| Full name | `<input type="text">` | A text field accepts names with spaces, hyphens, and apostrophes. I used `required` so the applicant must enter a name. |
| Email address | `<input type="email">` | Email is the required contact method. The browser checks the format of the address before submission. |
| Phone number | `<input type="tel">` | A telephone field accepts leading zeros, spaces, and international prefixes such as +234. Applicants can leave it blank. |
| Date of birth | `<input type="date">` | A date field gives the applicant a browser-provided way to enter or choose a calendar date. |
| Gender | `<input type="radio">` | The options share `name="gender"` so the applicant can choose one answer. Each option has its own label, and the group is optional. |
| Current experience level | `<select>` with `<option>` elements | A dropdown lets the applicant choose one level. The opening prompt has an empty value, so a selection is required. |
| Areas of interest | `<input type="checkbox">` | Applicants can select several interests. Each checkbox has a distinct value, and the legend identifies the question they answer together. |
| Preferred learning track | `<select>` with `<option>` elements | The applicant can explore several interests but must choose one preferred track. A dropdown records that single choice. |
| GitHub profile URL | `<input type="url">` | The field is optional. When an applicant enters a link, the browser checks its URL format. |
| Reason for joining | `<textarea>` | A multiline field gives applicants room to explain their goals. The required response must be 20–500 characters. |
| Weekly availability | `<input type="number">` | Availability is measured in hours per week. `min="1"`, `max="168"`, and `step="1"` limit the answer to whole hours in that range. |
| Agreement to mentorship rules | `<input type="checkbox">` | An initially unchecked, required checkbox lets applicants confirm that they agree after reading the rules. |
| Submit application | `<button type="submit">` | The button starts native form validation. Its visible text tells applicants what the button does. |