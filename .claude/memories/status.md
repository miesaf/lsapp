# Status

- Moved from Laravel 5.8 to **Laravel 13.44 + Vite** on 2026-11-27 (PR #21) to clear its Dependabot alerts. Models are
  `App\Models\{User,Post}`; `laravel/ui` keeps `Auth::routes()`.
- PR #22 (merged 2026-11-28, `3c4a1be`) closed a stored XSS: `posts/show` printed the post body raw, so any registered
  user could inject script for every visitor. Now `App\Support\PostHtml::clean()` (symfony/html-sanitizer,
  CKEditor-safe allowlist, no length limit) runs on store / update and again on display through `Post::safeBody()`,
  so old raw rows are safe too.
- **Rule:** never print a post body with `{!! $post->body !!}`; use `safeBody()`. Ownership checks on edit / update /
  delete exist.
- Tests: 33 pass; `tests/Feature/PostsTest.php` covers the XSS cases. 0 open alerts on 2026-11-28.
- Dependabot status across all of the owner's repos is kept in `miesaf/dimensikini-laravel`, `.claude/memories/github-repos.md`.
