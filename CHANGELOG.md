# Changelog

Historique des différences observées entre les versions analysées de l'application Disneyland Paris (`fr.disneylandparis.android`).

## v7.18 — 2026-12-09 (`versionCode 1017180298`)

Diff complet depuis `7.17.2` :

| Catégorie | Changement observé dans la `v7.18` |
| :--- | :--- |
| **Build & SDK** | `version: 7.18` (`versionCode 1017180298`, `BUILD_LABEL MAPLE_LAKE`), `minSdkVersion 29`, `targetSdkVersion 36`, packaging Split APKs inchangé. |
| **Clé de chambre (Mobile Access)** | Passage **NFC → BLE uniquement** : retrait du service HCE `allegion.accessnfccredential.services.AlAPDUService` et des permissions `NFC` / `BIND_NFC_SERVICE` ; SDK Allegion BLE étendu (`accesssdk` retravaillé, nouveaux `accesshub` / `accessblecredential`) ; nouvelle route `POST app/api/AccessRights/{accessRightId}/SaveLinkData` ; BouncyCastle étendu (`asn1`/`oer`/`its`) pour les certificats de credential BLE (V2X/ITS). |
| **Analytics** | Ajout du SDK **Amplitude** (`api.eu.amplitude.com`, `api2.amplitude.com`) aux côtés de Segment ; **AppDynamics** (`eumagent`) réduit. |
| **Cartographie** | `tilesConfig717.json` → `tilesConfig718.json`. |
| **GraphQL / Pass** | Surface JS stable : `AP_RESERVATIONS_QUERY_KEY`, `getMagicPassSummaryQuery` et le masquage PII (`********` sur `/bookings/`, `/orders/`, `/pass/apple/`, `/payment/`, `/reservations/`, `/ticket/`, `/unlink/`) inchangés ; une référence `ELIGIBLE_TICKET` supplémentaire. |
| **Churn** | Classes Java décompilées `31 577 → 30 305` (ajout `1 418`, retrait `2 690`, modif. `4 505`). |

> Analyse **statique** issue de la décompilation de `fr.disneylandparis.android` 7.18 (`jadx` 1.5.6 sur 7 DEX) et du diff du bundle Hermes 7.17.2 → 7.18. Aucun secret publié. La nouveauté majeure (clés de chambre BLE) relève des SDK natifs Allegion, hors du périmètre REST/GraphQL de ce client.

## v7.17.2 — 2026-11-27 (`versionCode 1017172292`)

Diff complet depuis `7.16.0` :

| Catégorie | Changement observé dans la `v7.17.2` |
| :--- | :--- |
| **Build & SDK** | `version: 7.17.2` (`versionCode 1017172292`), packaging **Split APKs**, `minSdkVersion` relevé à **29 (Android 10)**, `targetSdkVersion: 36`. |
| **GraphQL `activities`** | Ajout du champ `medias { type media { url } }` sur les entités retournées par `query activities`. |
| **GraphQL `page`** | Ajout du champ `borderColor` dans `StandardGlobal.keyReasons`. |
| **Pass & Réservations** | Ajout de `AP_RESERVATIONS_QUERY_KEY` (*Disneyland Pass*) ; retrait de `getMagicPassSummaryQuery`, `FEATURE_TICKET_LINKING` et `RNPassKitHelper`. |
| **Cartographie** | `tilesConfig714.json` → `tilesConfig717.json` (+2 307 tuiles zoom 17) ; ajout de `ORION_PREMIER_ACCESS_ICON`, `REFURBISHMENT_POI_ICON`, `PIN_TEARDROP_PATH_D`. |
| **Sécurité / Logs** | Ajout de masquage PII (`********`) sur `/bookings/`, `/orders/`, `/pass/apple/`, `/pass/id/`, `/payment/`, `/reservations/`, `/ticket/`, `/unlink/`. Suppression de `/guest/profile/consent` et `OLCI_NOTIFICATIONS_CONSENT_SECTION`. |
| **Stack Technique** | Migration réseau vers `ExpoNetwork` (remplace `RNCNetInfo` / `generate_204`), `ExpoLinearGradient`, support Android Edge-to-Edge (`IS_ANDROID_EDGE_TO_EDGE`), bandeau *Pull-to-refresh* sur `virtualQueue`. |

## v7.16.0 — 2026-09-14

Première version analysée (archivée sur la branche [`archive/v7.16`](../../tree/archive/v7.16)).
