# Waste Management App

A Flutter prototype for contributors such as restaurant operators to record waste information and for administrative users to review contributor reports.

## Application flow

- Firebase authentication state is observed at launch.
- Contributor and admin screens are separated; the app checks stored role information before choosing a dashboard.
- Contributor input is stored against contributor records in Cloud Firestore.
- The admin dashboard reads contributor records and opens a report view.

## Stack

Flutter/Dart, Firebase Authentication, Cloud Firestore, Firebase Storage/Database dependencies and flutter_dotenv. The manifest targets Dart >=2.19.6 and <3.0.0.

## Code map

- `lib/main.dart`: initialization, authentication listener and role routing.
- `lib/admin/`: admin login/dashboard/report interfaces.
- `lib/contributor/`: contributor login/dashboard and data entry.
- `lib/functions/`: Firebase/authentication helpers.
- `lib/model/`: contributor model.
- `lib/firebase_options.dart`: Firebase configuration.

## Development setup

Configure an isolated Firebase development project and its platform files using your own configuration, enable the authentication and database services used by the app, and restrict database rules to test users. The source calls `dotenv.load()`; supply a local development .env where needed and configure its asset declaration. Configuration references in the options module include `FIREBASE_API_KEY`, `FIREBASE_APP_ID`, `FIREBASE_MESSAGING_SENDER_ID` and `FIREBASE_PROJECT_ID`, with platform-specific domain, storage, measurement and client identifiers.

```bash
flutter pub get
flutter run
```

Use an emulator or a connected device. `flutter analyze` and `flutter test` are the standard checks; the repository includes an initial widget test. Runtime setup and backend rules were not verified.

## Limitations

Educational prototype. Confirm Firebase initialization, role enforcement in security rules, validation and test coverage before any production deployment. Never use real contributor data during local development.

## License

[MIT](LICENSE).

## Existing screenshots

![Screenshot_2023-08-29-08-47-27-85_a6324da239bd92f8d028252fc7e14cb8](https://github.com/suman1406/waste_manage/assets/119001618/3d4b389f-94af-450a-b284-32e8a73e1fd3)

![Screenshot_2023-08-29-08-48-04-76_a6324da239bd92f8d028252fc7e14cb8](https://github.com/suman1406/waste_manage/assets/119001618/eadc0250-0ea2-4b1d-be7c-2eddfbb8a84f)

![Screenshot_2023-08-29-08-48-38-68_a6324da239bd92f8d028252fc7e14cb8 (1)](https://github.com/suman1406/waste_manage/assets/119001618/c7e007d4-0367-470a-9998-1949dfcf4557)

![Screenshot_2023-08-29-08-48-47-85_a6324da239bd92f8d028252fc7e14cb8 (1)](https://github.com/suman1406/waste_manage/assets/119001618/d3677192-0c22-4d2c-9f59-f8324433c820)
