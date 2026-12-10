# Air polish booking (DEV)

A design prototype only. Nothing entered on this page is sent anywhere, and no appointment is booked.

This is Alonso's "Book a visit" prototype, copied from his Zak Dental design artifact. It is the booking step for the hidden DEV air polishing landing page on wellness32.com.
It is hosted here because the wellness32.com server's security filter blocks uploading this page through WordPress.

## For the real Denticon booking (not built yet)
- Every booking from this page books the appointment in Denticon and creates the patient's chart.
- Appointment notes: `AIR POLISH LEAD - Web Ad`, then the patient's "Comments or special requests" (see `pgAppointmentNote()` in index.html).
- "How did you hear about us?" is required and should use Denticon's referral list.
- Existing work to reuse: the zd_scheduling booking service that Eve uses to book real Denticon appointments.
