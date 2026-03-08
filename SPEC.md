# SaveIt Flutter Android App - Technical Brief

## Project Overview
SaveIt is a greenfield Flutter app for Android that allows users to save shared content (links, text, images) from other apps via Android share intents. It uses local-first architecture with Drift for offline SQLite storage, Riverpod for state management, Supabase for auth/sync/realtime backend, and Gemini 1.5 Flash for AI-generated summaries/tags.

## Tech Stack
- **Framework:** Flutter 3.24+, Dart 3.5+
- **State Management:** Riverpod 2.5.1
- **Local Database:** Drift 2.20.0 (SQLite)
- **Backend:** Supabase (auth, PostgreSQL, realtime)
- **AI:** Gemini 1.5 Flash
- **Target:** Android API 24+

## Database Schema

```dart
// lib/database/tables/saves_table.dart
class Saves extends Table {
  IntColumn get id => integer().autoIncrement()();
  TextColumn get type => textEnum<SaveType>()();
  TextColumn get title => text()();
  TextColumn get content => text()();
  TextColumn get imagePath => text().nullable()();
  TextColumn get summary => text().nullable()();
  TextColumn get tags => text().map(const StringListConverter())();
  DateTimeColumn get createdAt => dateTime().withDefault(currentDateAndTime)();
  DateTimeColumn get updatedAt => dateTime().withDefault(currentDateAndTime)();
  BoolColumn get synced => boolean().withDefault(const Constant(false))();
  TextColumn get remoteId => text().nullable()();
}
```

**DB Schema (pseudocode):**
```
table Saves {
  id integer primary key autoincrement,
  type enum('link','text','image'),
  title string,
  content string (url or text),
  imagePath? string,
  summary string?,
  tags jsonList<string>,
  createdAt datetime default now(),
  updatedAt datetime default now(),
  synced boolean default false,
  remoteId? string
}
```

## File Structure

| File | Change Type | Description |
|------|-------------|-------------|
| pubspec.yaml | CREATE | Dependencies: flutter_riverpod, drift, supabase_flutter, google_generative_ai, path_provider, share_plus, image_picker, intl |
| android/app/src/main/AndroidManifest.xml | CREATE | Add share intent filters for ACTION_SEND |
| lib/main.dart | CREATE | App entry: RiverpodScope + MaterialApp router |
| lib/app.dart | CREATE | Root widget: theme, routes, error handling |
| lib/providers/app_providers.dart | CREATE | Riverpod: databaseProvider, supabaseProvider, geminiProvider, savesNotifierProvider |
| lib/models/save_model.dart | CREATE | Data class: id, type enum, title, content, summary, tags, timestamps, synced |
| lib/database/database.dart | CREATE | Drift: AppDatabase class, Saves table, DAOs |
| lib/database/tables/saves_table.dart | CREATE | Drift table with indexes |
| lib/database/migrations/1_create_saves.dart | CREATE | Initial migration schema |
| lib/services/supabase_service.dart | CREATE | Client init, auth, CRUD ops, realtime listener |
| lib/services/gemini_service.dart | CREATE | API client: summarize, generateTags |
| lib/services/share_service.dart | CREATE | Handle incoming shares, parse intent data |
| lib/screens/home_screen.dart | CREATE | ListView of saves, FAB, pull-to-refresh |
| lib/screens/save_detail_screen.dart | CREATE | Detail view, AI buttons, edit/share/export |
| lib/screens/add_save_screen.dart | CREATE | Form for manual input, AI preview |
| lib/screens/settings_screen.dart | CREATE | Sync toggle, logout, API key input |
| lib/widgets/save_tile.dart | CREATE | Reusable list item |
| lib/widgets/ai_progress.dart | CREATE | Loading overlay for Gemini |
| lib/router.dart | CREATE | GoRouter configuration |
| test/widget_test.dart | CREATE | Basic widget tests |
| integration_test/app_test.dart | CREATE | E2E test |
| .env.example | CREATE | Environment variables template |

## Dependencies (pubspec.yaml)

```yaml
dependencies:
  flutter_riverpod: ^2.5.1
  drift: ^2.20.0
  sqlite3_flutter_libs: ^0.5.0
  supabase_flutter: ^2.6.0
  google_generative_ai: ^0.4.0
  go_router: ^14.0.0
  share_plus: ^7.2.0
  image_picker: ^1.1.0
  path_provider: ^2.1.0
  permission_handler: ^11.0.0
  intl: ^0.19.0
```

## Android Manifest - Share Intent

```xml
<intent-filter android:exported="true">
  <action android:name="android.intent.action.SEND" />
  <category android:name="android.intent.category.DEFAULT" />
  <data android:mimeType="text/plain" />
  <data android:mimeType="text/*" />
  <data android:mimeType="image/*" />
</intent-filter>
```

## Riverpod Providers

```dart
// lib/providers/app_providers.dart
final databaseProvider = Provider<AppDatabase>((ref) {
  return AppDatabase();
});

final supabaseProvider = Provider<SupabaseClient>((ref) {
  return SupabaseClient(
    Supabase.instance.client,
  );
});

final geminiProvider = Provider<GeminiService>((ref) {
  return GeminiService();
});

final savesNotifierProvider = StateNotifierProvider<SavesNotifier, AsyncValue<List<Save>>>((ref) {
  return SavesNotifier(ref.watch(databaseProvider));
});
```

## Gemini AI Prompts

**Summarization:**
```
Summarize this {content} in 3 bullet points, max 100 words.
```

**Tag Generation:**
```
Generate 3-5 relevant tags for this content.
```

## Integration Points

### 1. Share Intent (Share Service)
- Handle ACTION_SEND intents from other apps
- Parse text/plain, text/uri-list, image/* mime types
- Convert to SaveModel with appropriate type enum

### 2. AI Processing (Gemini Service)
- summarize(text/url): Generate 3-bullet summary
- generateTags(text): Create 3-5 relevant tags
- Cache results in DB to avoid repeated API calls

### 3. Sync (Supabase Service)
- Auth: email/password + OAuth
- CRUD operations on saves table
- Realtime listener for bi-directional sync
- Conflict resolution: last-write-wins

## Screens Specification

### Home Screen (`/`)
- ListView with SaveTile widgets
- Sort by createdAt (newest first)
- FAB for manual add
- Pull-to-refresh for sync
- Sync status badge on each item

### Save Detail Screen (`/save/:id`)
- Display title, content, image (if image type)
- AI Summary section (if available)
- Tags display
- "Generate Summary" button
- "Generate Tags" button
- Edit / Share / Export actions

### Add Save Screen (`/add`)
- Type selector (link/text/image)
- Form fields based on type
- AI Preview (shows what AI will generate)
- Save button
- Cancel button

### Settings Screen (`/settings`)
- Sync toggle (on/off)
- Logout button
- Gemini API Key input (secure storage)
- About section

## Risks & Mitigations

| Risk | Severity | Mitigation |
|------|----------|------------|
| Share intent parsing fails for edge formats | Medium | Unit test ShareService.parseIntent(); fallback to manual add |
| Offline-first sync conflicts | High | Supabase realtime + last-write-wins + conflict UI |
| Gemini API rate limits/costs | Medium | Cache summaries in DB, queue offline, user toggle |
| Drift schema migrations | Low | Versioned migrations; test upgrade paths |

## Edge Cases
- No internet on first sync — queue changes
- App kill during AI call — resume via notifier
- Large images from share — compress/resize before DB storage

## Implementation Plan (Step-by-Step)

1. **Scaffold Flutter project** (pubspec first, then lib/ folders)
2. **Implement models + Drift DB** (tables, DAOs, providers)
3. **Wire Riverpod providers** (DB, Supabase client, Gemini)
4. **Build core screens** (home list, detail)
5. **Add services** (share_handler, sync logic)
6. **Integrate AI** (Buttons trigger GeminiService calls)
7. **Router + theme/app shell**
8. **Permissions** (storage/images for Android 13+)
9. **Tests** (Unit, widget, integration)
10. **Polish** (error boundaries, loading states)

## Task Breakdown Estimate

| Phase | Days |
|-------|------|
| Setup + DB/models | 2 |
| State/providers + services | 2 |
| Screens/UI | 3 |
| Integrations (share/AI/sync) | 3 |
| Tests/QA | 2 |
| **Total** | **12 dev days** |

## Acceptance Criteria

### Home Screen
- [ ] Lists all saves sorted by createdAt (newest first)
- [ ] Shows sync status badge
- [ ] FAB opens Add Save screen
- [ ] Pull-to-refresh triggers sync

### Save Detail Screen
- [ ] Displays title, content, image (if applicable)
- [ ] Shows AI summary when available
- [ ] "Generate Summary" button calls Gemini
- [ ] "Generate Tags" button calls Gemini
- [ ] Edit / Share / Export actions work

### Add Save Screen
- [ ] Type selector works (link/text/image)
- [ ] Form validates input
- [ ] AI Preview shows before save
- [ ] Save persists to local DB

### Settings Screen
- [ ] Sync toggle enables/disables sync
- [ ] Logout clears session
- [ ] API key saved to secure storage

### E2E
- [ ] Share from Chrome → SaveIt opens → Content saved
- [ ] Offline save → Online → Sync completes
- [ ] AI summary generation works end-to-end
