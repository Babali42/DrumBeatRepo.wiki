# i18n Translation

## Setup
- Uses `@ngx-translate/core` for translations
- Translation files: `src/assets/i18n/fr.json` and `en.json`
- Browser language detection in `app.module.ts:21-25` (like theme service)
- Default: browser language (fr/en), fallback: en

## Usage in Templates
```html
<!-- Simple translation -->
{{ 'export.cancel' | translate }}

<!-- With parameters -->
{{ 'chooseBeat' | translate: { genre: selectedGenre } }}
```

## Translation File Structure
```json
{
  "export": {
    "cancel": "Annuler",
    "export": "Exporter"
  }
}
```

## Testing
For components using translate pipe, add to TestBed:
```typescript
TestBed.configureTestingModule({
  imports: [MyComponent, TranslateModule.forRoot()],
  providers: [provideTranslateService({ lang: 'en', fallbackLang: 'en' })]
})
```

## Adding New Translations
1. Add keys to both `fr.json` and `en.json`
2. Use nested structure for grouping (e.g., `export.*`, `controls.*`)
3. Run `npm test` to verify no regressions

## CI Test

There is a key consistency test in the CI.

It compares the .json of each language to the original in English and fails if a key is missing/different.