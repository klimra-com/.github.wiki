# System Check Document

## Website Pages Designs

### Logged out

- [ ] Home (`/`)
- [ ] Login (`/login`)
- [ ] Logout (`/logout`)
- [ ] Register (`/register`)
- [ ] My Rights (`/my-rights`)
- [ ] About Us (`/about-us`)
- [ ] FAQ (`/faq`)
- [ ] Privacy Policy (`/privacy-policy`)
- [ ] Terms of Service (`/terms-of-service`)
- [ ] Cookies (`/cookies`)
- [ ] Not Found (`/*`)
- [ ] Blog (`/blog`)
- [ ] Blog Individual (`/blog/:blogPostTitle`)
- [ ] Contact Us (`/contact-us`)

### Logged in

- [ ] My Trips (`/my-trips`)
- [ ] Uploading (`/upload`)
- [ ] Ticket (processing, not eligible, sent it, paid out) (`/ticket/:id`)
- [ ] Why Link Klimra (`/why-link-email`)
- [ ] Support Ticket (`/ticket/:id`)
- [ ] Navigation / Profile

# Web Functionalities

- [ ] Register Account with Google
- [ ] Register Account without Google
- [ ] Link Email (make sure to have a ticket to see that it appears in the my-trips page)
- [ ] Manual refresh email (make sure to have a new ticket in your email)
- [ ] Schedule Scan (you can manually trigger the lambda, but ensure in cloudwatch that it was automatically triggered within the last 24 hours)
- [ ] Upload two valid tickets (one with a single ticket inside and one with multiple inside)
- [ ] Delete a ticket
- [ ] Create a support message for a ticket
- [ ] Profile Changes (such as edit name, phone number, delete account)
