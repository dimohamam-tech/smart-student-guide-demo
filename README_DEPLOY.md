# Smart Student Guide demo deployment

This public demo bundle is sanitized. It contains no student accounts, student IDs, saved query history, staff contact list, or instructor/room assignments. Student sign-in currently uses the student ID as the password. Do not add real student records.

## Render

1. Use the public GitHub repository `dimohamam-tech/smart-student-guide-demo` to create a Render Web Service.
2. Choose Python as the runtime, set the build command to `python -m zipfile -e smart_student_guide_render.zip .`, and set the start command to `python server.py`.
3. Add `ADMIN_EMAIL` and `ADMIN_PASSWORD` as private environment variables in Render.

The free service may sleep after inactivity and has an ephemeral filesystem. Admin edits can be lost after a restart or redeploy. This is a demo deployment, not for real student records.
