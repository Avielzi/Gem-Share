# מפת הריפו (REPO_MAP)

> קובץ שנוצר אוטומטית. לא עורכים ידנית. מריצים מחדש:
> `python3 .claude/repo-map/repo_map.py`
> הגרסה ל-Claude: [`repo-map.json`](./repo-map.json). הגלובוס האינטראקטיבי: [`repo-map.html`](./repo-map.html) (מורידים ופותחים בדפדפן).

**36 קבצים, 73 קשרים, 1 הפניות שבורות.**

## תרשים

חץ מלא: קישור Markdown. חץ מקווקו: אזכור נתיב בתוך `backticks`. חץ עבה: import בקוד. צבע לפי `status`: ירוק approved, צהוב experimental, כתום draft, אפור deprecated, לבן בלי סטטוס. החצים שיוצאים מ-`INDEX.md` ומ-`README.md` לא מצוירים כי הם מפנים כמעט לכל קובץ. הם מופיעים בטבלאות וב-JSON.

```mermaid
flowchart LR
  n__gitattributes[".gitattributes"]
  n__gitignore[".gitignore"]
  n_App_tsx["App.tsx"]
  n_README_md["README.md"]
  n_constants_ts["constants.ts"]
  n_index_html["index.html"]
  n_index_tsx["index.tsx"]
  n_metadata_json["metadata.json"]
  n_package_json["package.json"]
  n_tsconfig_json["tsconfig.json"]
  n_types_ts["types.ts"]
  n_vite_config_ts["vite.config.ts"]
  subgraph n_dir__claude[".claude/"]
    n__claude_settings_json["settings.json"]
  end
  subgraph n_dir_components["components/"]
    n_components_ApiKeyModal_tsx["ApiKeyModal.tsx"]
    n_components_CategoryFilter_tsx["CategoryFilter.tsx"]
    n_components_GemCard_tsx["GemCard.tsx"]
    n_components_GemFormModal_tsx["GemFormModal.tsx"]
    n_components_GemRunnerModal_tsx["GemRunnerModal.tsx"]
    n_components_Header_tsx["Header.tsx"]
    n_components_Icon_tsx["Icon.tsx"]
    n_components_StarterGemCard_tsx["StarterGemCard.tsx"]
    n_components_StatsBanner_tsx["StatsBanner.tsx"]
  end
  subgraph n_dir_data["data/"]
    n_data_starterGems_ts["starterGems.ts"]
  end
  subgraph n_dir_hooks["hooks/"]
    n_hooks_useEncryption_ts["useEncryption.ts"]
    n_hooks_useGems_ts["useGems.ts"]
    n_hooks_useLanguage_ts["useLanguage.ts"]
    n_hooks_useLocalStorage_ts["useLocalStorage.ts"]
    n_hooks_useTheme_ts["useTheme.ts"]
  end
  subgraph n_dir_pages["pages/"]
    n_pages_HomePage_tsx["HomePage.tsx"]
    n_pages_RunPage_tsx["RunPage.tsx"]
    n_pages_SettingsPage_tsx["SettingsPage.tsx"]
    n_pages_SharePage_tsx["SharePage.tsx"]
  end
  subgraph n_dir_services["services/"]
    n_services_dbService_ts["dbService.ts"]
    n_services_geminiService_ts["geminiService.ts"]
  end
  subgraph n_dir_utils["utils/"]
    n_utils_helpers_ts["helpers.ts"]
    n_utils_translations_ts["translations.ts"]
  end
  n_App_tsx ==> n_components_Header_tsx
  n_App_tsx ==> n_hooks_useGems_ts
  n_App_tsx ==> n_hooks_useLanguage_ts
  n_App_tsx ==> n_hooks_useTheme_ts
  n_App_tsx ==> n_pages_HomePage_tsx
  n_App_tsx ==> n_pages_RunPage_tsx
  n_App_tsx ==> n_pages_SettingsPage_tsx
  n_App_tsx ==> n_pages_SharePage_tsx
  n_components_CategoryFilter_tsx ==> n_hooks_useLanguage_ts
  n_components_CategoryFilter_tsx ==> n_types_ts
  n_components_GemCard_tsx ==> n_components_Icon_tsx
  n_components_GemCard_tsx ==> n_constants_ts
  n_components_GemCard_tsx ==> n_hooks_useLanguage_ts
  n_components_GemCard_tsx ==> n_types_ts
  n_components_GemCard_tsx ==> n_utils_helpers_ts
  n_components_GemFormModal_tsx ==> n_components_Icon_tsx
  n_components_GemFormModal_tsx ==> n_constants_ts
  n_components_GemFormModal_tsx ==> n_hooks_useEncryption_ts
  n_components_GemFormModal_tsx ==> n_hooks_useLanguage_ts
  n_components_GemFormModal_tsx ==> n_services_geminiService_ts
  n_components_GemFormModal_tsx ==> n_types_ts
  n_components_GemRunnerModal_tsx ==> n_hooks_useEncryption_ts
  n_components_GemRunnerModal_tsx ==> n_hooks_useLanguage_ts
  n_components_GemRunnerModal_tsx ==> n_services_dbService_ts
  n_components_GemRunnerModal_tsx ==> n_services_geminiService_ts
  n_components_GemRunnerModal_tsx ==> n_types_ts
  n_components_Header_tsx ==> n_components_Icon_tsx
  n_components_Header_tsx ==> n_hooks_useLanguage_ts
  n_components_Header_tsx ==> n_hooks_useTheme_ts
  n_components_StarterGemCard_tsx ==> n_components_Icon_tsx
  n_components_StarterGemCard_tsx ==> n_constants_ts
  n_components_StarterGemCard_tsx ==> n_hooks_useLanguage_ts
  n_components_StarterGemCard_tsx ==> n_types_ts
  n_components_StatsBanner_tsx ==> n_hooks_useLanguage_ts
  n_components_StatsBanner_tsx ==> n_services_dbService_ts
  n_components_StatsBanner_tsx ==> n_types_ts
  n_constants_ts ==> n_types_ts
  n_data_starterGems_ts ==> n_types_ts
  n_hooks_useEncryption_ts ==> n_types_ts
  n_hooks_useGems_ts ==> n_services_dbService_ts
  n_hooks_useGems_ts ==> n_types_ts
  n_hooks_useGems_ts ==> n_utils_helpers_ts
  n_hooks_useLanguage_ts ==> n_types_ts
  n_hooks_useLanguage_ts ==> n_utils_translations_ts
  n_index_tsx ==> n_App_tsx
  n_pages_HomePage_tsx ==> n_components_CategoryFilter_tsx
  n_pages_HomePage_tsx ==> n_components_GemCard_tsx
  n_pages_HomePage_tsx ==> n_components_GemFormModal_tsx
  n_pages_HomePage_tsx ==> n_components_GemRunnerModal_tsx
  n_pages_HomePage_tsx ==> n_components_StarterGemCard_tsx
  n_pages_HomePage_tsx ==> n_components_StatsBanner_tsx
  n_pages_HomePage_tsx ==> n_constants_ts
  n_pages_HomePage_tsx ==> n_data_starterGems_ts
  n_pages_HomePage_tsx ==> n_hooks_useGems_ts
  n_pages_HomePage_tsx ==> n_hooks_useLanguage_ts
  n_pages_HomePage_tsx ==> n_services_geminiService_ts
  n_pages_HomePage_tsx ==> n_types_ts
  n_pages_RunPage_tsx ==> n_hooks_useEncryption_ts
  n_pages_RunPage_tsx ==> n_hooks_useLanguage_ts
  n_pages_RunPage_tsx ==> n_services_geminiService_ts
  n_pages_RunPage_tsx ==> n_types_ts
  n_pages_RunPage_tsx ==> n_utils_helpers_ts
  n_pages_SettingsPage_tsx ==> n_components_GemFormModal_tsx
  n_pages_SettingsPage_tsx ==> n_hooks_useGems_ts
  n_pages_SettingsPage_tsx ==> n_hooks_useLanguage_ts
  n_pages_SettingsPage_tsx ==> n_services_geminiService_ts
  n_pages_SettingsPage_tsx ==> n_types_ts
  n_pages_SharePage_tsx ==> n_components_Icon_tsx
  n_pages_SharePage_tsx ==> n_hooks_useGems_ts
  n_pages_SharePage_tsx ==> n_hooks_useLanguage_ts
  n_pages_SharePage_tsx ==> n_types_ts
  n_pages_SharePage_tsx ==> n_utils_helpers_ts
  n_services_dbService_ts ==> n_types_ts
```

## הקבצים המרכזיים

הקבצים שהכי הרבה קבצים אחרים מפנים אליהם.

| קובץ | נכנסים | יוצאים | סטטוס |
|---|---|---|---|
| [`types.ts`](./types.ts) | 16 | 0 | - |
| [`hooks/useLanguage.ts`](./hooks/useLanguage.ts) | 12 | 2 | - |
| [`components/Icon.tsx`](./components/Icon.tsx) | 5 | 0 | - |
| [`services/geminiService.ts`](./services/geminiService.ts) | 5 | 0 | - |
| [`constants.ts`](./constants.ts) | 4 | 1 | - |
| [`hooks/useGems.ts`](./hooks/useGems.ts) | 4 | 3 | - |
| [`utils/helpers.ts`](./utils/helpers.ts) | 4 | 0 | - |
| [`hooks/useEncryption.ts`](./hooks/useEncryption.ts) | 3 | 1 | - |
| [`services/dbService.ts`](./services/dbService.ts) | 3 | 1 | - |
| [`components/GemFormModal.tsx`](./components/GemFormModal.tsx) | 2 | 6 | - |

## כל הקבצים

| קובץ | סוג | סטטוס | נכנסים | יוצאים | כותרת |
|---|---|---|---|---|---|
| [`.claude/settings.json`](./.claude/settings.json) | config | - | 0 | 0 |  |
| [`.gitattributes`](./.gitattributes) | asset | - | 0 | 0 |  |
| [`.gitignore`](./.gitignore) | asset | - | 0 | 0 |  |
| [`App.tsx`](./App.tsx) | code | - | 1 | 8 |  |
| [`README.md`](./README.md) | doc | - | 0 | 0 | 💎 Gem-Share |
| [`components/ApiKeyModal.tsx`](./components/ApiKeyModal.tsx) | code | - | 0 | 0 |  |
| [`components/CategoryFilter.tsx`](./components/CategoryFilter.tsx) | code | - | 1 | 2 |  |
| [`components/GemCard.tsx`](./components/GemCard.tsx) | code | - | 1 | 5 |  |
| [`components/GemFormModal.tsx`](./components/GemFormModal.tsx) | code | - | 2 | 6 |  |
| [`components/GemRunnerModal.tsx`](./components/GemRunnerModal.tsx) | code | - | 1 | 5 |  |
| [`components/Header.tsx`](./components/Header.tsx) | code | - | 1 | 3 |  |
| [`components/Icon.tsx`](./components/Icon.tsx) | code | - | 5 | 0 |  |
| [`components/StarterGemCard.tsx`](./components/StarterGemCard.tsx) | code | - | 1 | 4 |  |
| [`components/StatsBanner.tsx`](./components/StatsBanner.tsx) | code | - | 1 | 3 |  |
| [`constants.ts`](./constants.ts) | code | - | 4 | 1 |  |
| [`data/starterGems.ts`](./data/starterGems.ts) | code | - | 1 | 1 |  |
| [`hooks/useEncryption.ts`](./hooks/useEncryption.ts) | code | - | 3 | 1 |  |
| [`hooks/useGems.ts`](./hooks/useGems.ts) | code | - | 4 | 3 |  |
| [`hooks/useLanguage.ts`](./hooks/useLanguage.ts) | code | - | 12 | 2 |  |
| [`hooks/useLocalStorage.ts`](./hooks/useLocalStorage.ts) | code | - | 0 | 0 |  |
| [`hooks/useTheme.ts`](./hooks/useTheme.ts) | code | - | 2 | 0 |  |
| [`index.html`](./index.html) | asset | - | 0 | 0 |  |
| [`index.tsx`](./index.tsx) | code | - | 0 | 1 |  |
| [`metadata.json`](./metadata.json) | config | - | 0 | 0 |  |
| [`package.json`](./package.json) | config | - | 0 | 0 |  |
| [`pages/HomePage.tsx`](./pages/HomePage.tsx) | code | - | 1 | 12 |  |
| [`pages/RunPage.tsx`](./pages/RunPage.tsx) | code | - | 1 | 5 |  |
| [`pages/SettingsPage.tsx`](./pages/SettingsPage.tsx) | code | - | 1 | 5 |  |
| [`pages/SharePage.tsx`](./pages/SharePage.tsx) | code | - | 1 | 5 |  |
| [`services/dbService.ts`](./services/dbService.ts) | code | - | 3 | 1 |  |
| [`services/geminiService.ts`](./services/geminiService.ts) | code | - | 5 | 0 |  |
| [`tsconfig.json`](./tsconfig.json) | config | - | 0 | 0 |  |
| [`types.ts`](./types.ts) | code | - | 16 | 0 |  |
| [`utils/helpers.ts`](./utils/helpers.ts) | code | - | 4 | 0 |  |
| [`utils/translations.ts`](./utils/translations.ts) | code | - | 1 | 0 |  |
| [`vite.config.ts`](./vite.config.ts) | code | - | 0 | 0 |  |

## בריאות הריפו

### הפניות שבורות

| מקור | הפניה |
|---|---|
| `README.md` | `.env.local` |

### קבצים ששום קובץ לא מפנה אליהם

- `README.md`
- `components/ApiKeyModal.tsx`
- `hooks/useLocalStorage.ts`
- `index.tsx`
- `vite.config.ts`
