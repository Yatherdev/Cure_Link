# Cure Link

**A Flutter healthcare app for Egypt that puts doctors, hospitals and pharmacies in one app: find a doctor, book an appointment, order a medicine, read health articles, or ask an AI assistant a question.**

Seeing a doctor, filling a prescription and finding the right pharmacy are three separate errands that each start with a phone call. Cure Link puts them behind one account: the patient searches by specialty, sees the doctor's details and books a slot; the same app lists hospitals, a pharmacy catalogue with a cart, and a health feed. An assistant chat answers general questions and can look at a photo of a prescription or a symptom.

The app has four account types, and the account decides what you see: patient, doctor, pharmacy and hospital.

| | |
|---|---|
| **Platform** | Android, iOS, web (all three folders present) |
| **Language** | Dart, SDK `^3.8.1` |
| **Framework** | Flutter, Material |
| **State** | `flutter_bloc` cubits, plus streams straight from Firestore |
| **Backend** | Firebase: Auth, Cloud Firestore |
| **Network** | `dio` |
| **UI** | `google_nav_bar`, `smooth_page_indicator`, Lottie, SVG icons |

---

## Features

### Accounts

Sign up takes an email, a password and a role, and writes the profile to the Firestore collection that matches the role: `users` for a patient, `doctors`, `pharmacies` or `hospitals`. Sign-in reads the same four collections to work out who is signing in, so the profile screen knows whether it is showing a patient or a practice. Password reset is a separate flow with its own screen.

### Doctors and appointments

A doctor list with a "top doctors" section on the home screen, a details screen with specialty, rating, years of experience, fee and about text, and a booking screen that picks a day and an hour slot, asks for the reason for the visit, shows the fee, and writes the appointment to the `Schedule` collection with the patient's name, photo, the doctor's details and the total.

### Hospitals

A hospital list and a details screen. Each hospital carries its specialty, address, opening hours, a 24-hour flag, a phone number and a description, plus coordinates.

### Pharmacy and cart

A medicine catalogue with a details screen, and a cart that adds medicines with a quantity, merges repeats of the same item, and totals a subtotal plus a fixed one pound handling charge. The cart lives in a singleton service for the session.

### Health articles

The home screen carries a health feed pulled from a news API (health category, five articles per page, paged on scroll), with an article details screen and a favourites list.

### AI assistant

A chat screen backed by Gemini 2.0 Flash over REST. It sends the typed message, and can attach an image from the gallery or the camera as an inline part, so a photo of a prescription or a rash can go with the question.

### Chat between accounts

A direct chat built on Firestore: a `chats/{chatId}/messages` collection for the messages, and an `active_chats` list under each user so the chat list loads without scanning every message. A user is found by email to start a conversation.

### The rest

Onboarding carousel, splash, FAQs, profile, appointment schedule and favourites screens.

---

## Architecture

```
lib/
  cubits/       login_sigin, profile, favorites, top_doctor (Bloc/Cubit)
  models/       doctor, hospital, medicine, cart item, booking, article, chat, user
  screens/      one folder per screen, 20 screens
  services/     appointment, cart, chat, message chat, AI chat, articles, top doctors
  widgets/      cards, list views, form fields, navigation bar, chat bubbles
  utils/        colours, text styles, icons, images, validation, animation
  main.dart     Firebase init, three cubits provided above the app
```

Screens read data through the services, and the services are the only place that touches Firestore, `dio` or Firebase Auth. State is split by concern: three cubits are created in `main.dart` (login, profile, favourites) and the doctor list has its own. Lists that come from Firestore use `StreamBuilder` directly, which keeps the doctor, hospital and chat screens live without an extra layer.

---

## Tech stack

| Layer | Choice |
|---|---|
| UI | Flutter, Material, `google_nav_bar`, `smooth_page_indicator` |
| Animation | `lottie`, custom animation helpers |
| State | `flutter_bloc` 9 cubits, `StreamBuilder` for Firestore |
| Auth | `firebase_auth` 6, email and password |
| Database | `cloud_firestore` 6 |
| HTTP | `dio` 5 |
| Media | `image_picker`, `flutter_svg`, `cached_network_image` |
| Local | `shared_preferences` |

---

## Firestore layout

| Path | Holds |
|---|---|
| `users/{uid}` | patient profile |
| `doctors/{uid}` | doctor profile |
| `pharmacies/{uid}` | pharmacy profile |
| `hospitals/{uid}` | hospital profile |
| `Schedule/{autoId}` | a booked appointment: doctor, patient, day, hour, reason, total |
| `chats/{chatId}/messages/{id}` | messages of one conversation |
| `users/{uid}/active_chats/{chatId}` | the conversations a user can see in the chat list |

There are no Firestore security rules in this repository. Before putting a build in front of real users, add rules that scope each collection to the signed-in user, and treat the `Schedule` writes as something only the booking user can create.

---

## Getting started

### Prerequisites

- Flutter with Dart `^3.8.1`
- A Firebase project you control, with Auth (email and password) and Firestore enabled
- Android Studio or Xcode if you want a device build

### 1. Clone and install

```bash
git clone https://github.com/Yatherdev/Cure_Link.git
cd Cure_Link
flutter pub get
```

### 2. Connect your Firebase project

`lib/firebase_options.dart` carries the Firebase configuration this app was built against. Point the app at your own project instead:

```bash
dart pub global activate flutterfire_cli
flutterfire configure
```

That rewrites `lib/firebase_options.dart` for your project. Then enable Email/Password in Firebase Authentication and create a Firestore database.

### 3. API keys

Two services call external APIs from the client: the AI assistant (Gemini) in `lib/services/chat_ai_service.dart`, and the health feed (a news API) in `lib/services/health_article_services.dart`. Each one has its key written in the source. Put your own keys in, and keep them out of the repository before you publish a build: a key in a mobile binary can be read by anyone who has the app.

### 4. Run

```bash
flutter run
```

### 5. Build

```bash
flutter build apk --release
```

The release build needs your own signing key; no keystore is included in the repository.

---

## Testing

`test/widget_test.dart` is the Flutter default and does not cover the app. There are no tests for the services or the cubits yet.

```bash
flutter test
```

---

## Status

Working: the four account types, sign-in and sign-up, the doctor list and booking, the hospital list, the medicine catalogue with a cart, the health feed, the AI assistant, and direct chat.

Known gaps, in the order they would bite:

- The cart and the article favourites live in memory, so both are lost when the app closes.
- No Firestore security rules are committed.
- The AI and news API keys are in the source.
- No screenshots are committed, and the app is not deployed publicly, so there is nothing to look at without building it.
- There are no tests beyond the Flutter default.
