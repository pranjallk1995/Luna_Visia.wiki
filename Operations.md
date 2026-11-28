## Database UI

Use [Adminer in Luna Sentia](https://github.com/pranjallk1995/Luna_Sentia/wiki/Operations#database-ui) at
<http://127.0.0.1:19000>. It reaches every Luna database over the shared private
`luna_sentia_network`; the database port itself remains unavailable from the host. Use:

- System: `PostgreSQL`
- Server: `luna-sentia-db` (the same server holds every Luna app's database)
- Username: `lunavisia`
- Password: your `POSTGRES_PASSWORD`, or `lunavisia-dev` when unset
- Database: `lunavisia`

