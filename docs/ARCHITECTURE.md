# Architecture and verification

## System boundaries

The web application serves managers; the Flutter application serves employees. Both use Supabase services for authentication and data access. The documented backend includes PostgreSQL, Storage and Edge Functions.

```mermaid
flowchart LR
 W[Next.js management dashboard] --> S[Supabase services]
 M[Flutter employee app] --> S
 S --> D[(PostgreSQL)]
 S --> F[Storage]
 S --> E[Edge Functions]
```

This is a high-level overview, not a verified deployment topology.

## Design considerations

- Separate employee and manager workflows to keep each interface focused.
- Keep administrative credentials outside client applications.
- Enforce company isolation and role permissions on the backend, not only in the interface.
- Treat location, photographs and employee documents as sensitive personal data.
- Lumo AI should respect the same access boundaries as other features. Its responses should not be treated as authoritative HR decisions.

## Verification checklist

These checks are proposed; no passing results are claimed.

- [ ] Web lint and production build (`npm run lint`, `npm run build`).
- [ ] Mobile static analysis and tests (`flutter analyze`, `flutter test`).
- [ ] Authentication and password recovery.
- [ ] Attendance with denied location permission, poor GPS accuracy and duplicate submissions.
- [ ] Cross-company access denial and role restrictions.
- [ ] Private document access and signed URL expiry.
- [ ] AI access restrictions, unsupported questions and handling of sensitive data.

## Demonstration

Use a dedicated test company and synthetic employee records. Capture the manager dashboard, employee attendance workflow and Lumo AI interface only after verifying that no personal data or credentials are visible. Record the tested version and date alongside the screenshots.
