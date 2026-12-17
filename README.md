# Bayti: Real-Estate App

A Flutter real-estate app to browse, save and publish property listings, with map-based locations and a Back4App (Parse Server) backend, in Arabic and English.

## Features

- Browse real-estate listings from a dashboard
- Favorites
- Notifications
- Expired offers
- Add a new listing with photos, details and location
- City and region selection, Google Maps and current location

## Architecture

Feature-first **Clean Architecture**: `data`, `domain` and `presentation` layers per feature, with shared code in `core`.

```
lib/source/
├── core/            # network, error handling, storage, themes, translations, enums, use cases
├── features/
│   ├── dashboard_real_estate/
│   ├── dashboard_favorite/
│   ├── dashboard_notification/
│   ├── dashboard_offers_expired/
│   ├── new_real_estate/   # data / domain / presentation
│   └── location/
├── global_widgets/
└── routes/
```

- Errors are returned as `Either<Failure, T>` (dartz).
- One Dio client with connectivity checks, plus the Parse SDK for the Back4App backend.

## Tech stack

Flutter · Dart · GetX · Back4App (parse_server_sdk_flutter) · Dio · dartz · Equatable · google_maps_flutter · geolocator · image_picker · cached_network_image · flutter_staggered_animations · Arabic/English localization

## Getting started

```sh
flutter pub get
flutter run
```

Add your own Google Maps API key and Back4App keys before running.
