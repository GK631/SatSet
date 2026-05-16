# HematKu — Vibe Guide

Always read this file before writing any new component or screen.

## App Identity
- **Name**: HematKu ("Hemat" = frugal/savings in Indonesian)
- **Tagline**: Belanja Lebih Hemat — Shop Smarter
- **Vibe**: Professional, trustworthy, energetic — inspired by Shopee and Traveloka

## Color Palette
- **Primary**: `#EE4D2D` (Shopee-inspired red)
- **Primary Dark**: `#C73E24`
- **Primary Light**: `#FF6B4A`
- **Accent**: `#FF8800` (warm orange)
- **Background**: `#F5F5F5`
- **Surface**: `#FFFFFF`
- **Text Primary**: `#1A1A1A`
- **Text Secondary**: `#666666`
- **Text Muted**: `#999999`
- **Success**: `#00B14F`
- **Warning**: `#FF8800`
- **Destructive**: `#EE4D2D`
- **Star/Rating**: `#FFB800`
- **Border**: `#E8E8E8`

## Currency Formatting
Always format prices using:
```ts
new Intl.NumberFormat('id-ID', { style: 'currency', currency: 'IDR', minimumFractionDigits: 0 }).format(price)
```
Example output: `Rp 125.000`

## Location Priority
- Always prioritize and surface results from **Jabodetabek** (Jakarta, Bogor, Depok, Tangerang, Bekasi) first unless the user filters by a specific city.
- Display the seller city prominently with a map-pin icon.
- Abbreviate "DKI Jakarta" → "Jakarta"

## Stores Supported
| Store | Color | Deep Link Scheme |
|-------|-------|-----------------|
| Tokopedia | `#42B549` | `tokopedia://` |
| Shopee | `#EE4D2D` | `shopeeid://` |
| Lazada | `#0F146D` | `lazada://` (browser fallback) |
| Blibli | `#0095DA` | browser only |

## Icons
- **Only use** `lucide-react-native` for a modern, consistent icon set.
  Install: `lucide-react-native` (already in devDependencies; requires `react-native-svg`)
- **Never use** emojis as icons
- Key icon mappings:
  | Purpose          | Lucide component    |
  |------------------|---------------------|
  | Search           | `Search`            |
  | Heart/Watchlist  | `Heart`             |
  | Location/Pin     | `MapPin`            |
  | Star / Rating    | `Star`              |
  | Filter           | `SlidersHorizontal` |
  | Sort             | `ArrowUpDown`       |
  | Cart / Buy       | `ShoppingCart`      |
  | Back arrow       | `ArrowLeft`         |
  | Store            | `Store`             |
  | Bell / Alert     | `Bell`              |
  | Coins / Savings  | `Coins`             |
  | Check            | `Check`             |
  | X / Close        | `X`                 |

## Styling
- Use **NativeWind** (`className` prop) for layout utilities, spacing, and flex helpers.
- Use React Native `StyleSheet` for complex styles (shadows, platform conditionals, intricate layout).
- Both can coexist: NativeWind for structural layout, StyleSheet for fine-grained control.
- Tailwind config is at `tailwind.config.js`; global CSS entry is `global.css`.

## Typography
- **Font Family**: Poppins (friendly, modern, matches the red-energy vibe)
- **Weights**: 400 (Regular), 500 (Medium), 600 (SemiBold), 700 (Bold)
- **Sizes**: Display 28pt, H1 22pt, H2 18pt, H3 16pt, Body 14pt, Caption 12pt, Tiny 10pt

## Spacing & Radius
- **Base spacing unit**: 8px
- **Card radius**: 12px
- **Button radius**: 10px
- **Input radius**: 10px
- **Badge radius**: 6px
- **Pill radius**: 20px

## Component Standards
- Every card must have a subtle shadow: `elevation: 2` (Android), `shadowOpacity: 0.08` (iOS)
- Loading states: ActivityIndicator in primary color
- Empty states: Icon + short Indonesian text (e.g., "Belum ada produk di watchlist")
- All prices: IDR formatted (see above)
- All ratings: Show star icons + numeric rating + "(jumlah ulasan)"
- Out of stock: Gray overlay + "Stok Habis" badge

## Language
- UI text uses **Indonesian** (Bahasa Indonesia)
- Keep it short and punchy: "Cari", "Urutkan", "Filter", "Beli Sekarang", "Simpan", "Watchlist"
