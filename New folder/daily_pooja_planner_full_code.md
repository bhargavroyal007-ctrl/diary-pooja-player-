# Daily Pooja Planner: Full Project Code

Created by Bhuumula Bhargava Reddy

Copy each section into the file path shown in its heading. Run `flutter pub get`, then `flutter gen-l10n`, then `flutter run`.

---

## pubspec.yaml

```yaml
name: daily_pooja_planner
description: Daily Pooja Planner - Telugu, English, Kannada
publish_to: 'none'
version: 1.0.0+1

environment:
  sdk: '>=3.0.0 <4.0.0'

dependencies:
  flutter:
    sdk: flutter
  flutter_localizations:
    sdk: flutter
  intl: any
  sqflite: ^2.3.0
  path: ^1.8.3
  geolocator: ^11.0.0
  just_audio: ^0.9.36
  table_calendar: ^3.0.9
  uuid: ^4.3.3
  file_picker: ^8.0.0
  audio_service: ^0.18.12

flutter:
  uses-material-design: true
  generate: true
  fonts:
    - family: NotoSansTelugu
      fonts:
        - asset: assets/fonts/NotoSansTelugu-Regular.ttf
    - family: NotoSansKannada
      fonts:
        - asset: assets/fonts/NotoSansKannada-Regular.ttf
  assets:
    - assets/data/
    - assets/audio/
```

---

## l10n.yaml (project root)

```yaml
arb-dir: lib/l10n
template-arb-file: app_en.arb
output-localization-file: app_localizations.dart
```

---

## lib/l10n/app_en.arb

```json
{
  "@@locale": "en",
  "appTitle": "Daily Pooja Planner",
  "brandLine": "Created by Bhuumula Bhargava Reddy",
  "notebookHint": "Add a note or item",
  "addNote": "Add",
  "categoryPoojaSamagri": "Pooja Samagri",
  "categoryGroceries": "Groceries",
  "categoryTask": "Task",
  "playlistTitle": "Puja Playlist",
  "uploadAudio": "Upload audio",
  "playlistEmpty": "No tracks yet. Tap Upload audio to add your recordings.",
  "weeklyGuideTitle": "Weekly Guide",
  "gayatriMantra": "Gayatri Mantra"
}
```

## lib/l10n/app_te.arb

```json
{
  "@@locale": "te",
  "appTitle": "డైలీ పూజా ప్లానర్",
  "brandLine": "సృష్టికర్త: భూముల భార్గవ రెడ్డి",
  "notebookHint": "నోట్ లేదా వస్తువు జోడించండి",
  "addNote": "జోడించు",
  "categoryPoojaSamagri": "పూజా సామగ్రి",
  "categoryGroceries": "కిరాణా సామాన్లు",
  "categoryTask": "పని",
  "playlistTitle": "పూజా ప్లేలిస్ట్",
  "uploadAudio": "ఆడియో అప్‌లోడ్",
  "playlistEmpty": "ఇంకా ట్రాక్‌లు లేవు. మీ రికార్డింగ్‌లు జోడించడానికి ఆడియో అప్‌లోడ్ నొక్కండి.",
  "weeklyGuideTitle": "వారపు గైడ్",
  "gayatriMantra": "గాయత్రీ మంత్రం"
}
```

## lib/l10n/app_kn.arb

```json
{
  "@@locale": "kn",
  "appTitle": "ಡೈಲಿ ಪೂಜಾ ಪ್ಲಾನರ್",
  "brandLine": "ರಚಿಸಿದವರು: ಭೂಮುಲ ಭಾರ್ಗವ ರೆಡ್ಡಿ",
  "notebookHint": "ಟಿಪ್ಪಣಿ ಅಥವಾ ವಸ್ತು ಸೇರಿಸಿ",
  "addNote": "ಸೇರಿಸಿ",
  "categoryPoojaSamagri": "ಪೂಜಾ ಸಾಮಗ್ರಿ",
  "categoryGroceries": "ದಿನಸಿ",
  "categoryTask": "ಕೆಲಸ",
  "playlistTitle": "ಪೂಜಾ ಪ್ಲೇಲಿಸ್ಟ್",
  "uploadAudio": "ಆಡಿಯೋ ಅಪ್‌ಲೋಡ್",
  "playlistEmpty": "ಇನ್ನೂ ಟ್ರ್ಯಾಕ್‌ಗಳಿಲ್ಲ. ನಿಮ್ಮ ರೆಕಾರ್ಡಿಂಗ್‌ಗಳನ್ನು ಸೇರಿಸಲು ಆಡಿಯೋ ಅಪ್‌ಲೋಡ್ ಒತ್ತಿ.",
  "weeklyGuideTitle": "ವಾರದ ಮಾರ್ಗದರ್ಶಿ",
  "gayatriMantra": "ಗಾಯತ್ರಿ ಮಂತ್ರ"
}
```

---

## lib/main.dart

```dart
import 'package:audio_service/audio_service.dart';
import 'package:flutter/material.dart';
import 'package:flutter_localizations/flutter_localizations.dart';
import 'core/audio/audio_handler.dart';
import 'core/audio/audio_service_holder.dart';
import 'l10n/app_localizations.dart';
import 'features/splash/splash_screen.dart';

Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();
  audioHandler = await AudioService.init(
    builder: () => PoojaAudioHandler(),
    config: const AudioServiceConfig(
      androidNotificationChannelId: 'com.example.daily_pooja_planner.audio',
      androidNotificationChannelName: 'Pooja Playback',
      androidNotificationOngoing: true,
    ),
  );
  runApp(const PoojaPlannerApp());
}

class PoojaPlannerApp extends StatefulWidget {
  const PoojaPlannerApp({super.key});

  static _PoojaPlannerAppState? of(BuildContext context) =>
      context.findAncestorStateOfType<_PoojaPlannerAppState>();

  @override
  State<PoojaPlannerApp> createState() => _PoojaPlannerAppState();
}

class _PoojaPlannerAppState extends State<PoojaPlannerApp> {
  Locale _locale = const Locale('te');

  void setLocale(Locale locale) => setState(() => _locale = locale);

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Daily Pooja Planner',
      debugShowCheckedModeBanner: false,
      locale: _locale,
      supportedLocales: const [Locale('te'), Locale('en'), Locale('kn')],
      localizationsDelegates: const [
        AppLocalizations.delegate,
        GlobalMaterialLocalizations.delegate,
        GlobalWidgetsLocalizations.delegate,
        GlobalCupertinoLocalizations.delegate,
      ],
      theme: ThemeData(
        colorSchemeSeed: const Color(0xFFFF9933),
        useMaterial3: true,
      ),
      home: const SplashScreen(),
    );
  }
}
```

---

## lib/core/audio/audio_service_holder.dart

```dart
import 'audio_handler.dart';

late PoojaAudioHandler audioHandler;
```

---

## lib/core/audio/audio_handler.dart

```dart
import 'package:audio_service/audio_service.dart';
import 'package:just_audio/just_audio.dart';

class PoojaAudioHandler extends BaseAudioHandler with SeekHandler {
  final _player = AudioPlayer();

  PoojaAudioHandler() {
    _player.playbackEventStream.listen((event) {
      playbackState.add(playbackState.value.copyWith(
        controls: [
          MediaControl.rewind,
          _player.playing ? MediaControl.pause : MediaControl.play,
          MediaControl.stop,
          MediaControl.fastForward,
        ],
        processingState: const {
          ProcessingState.idle: AudioProcessingState.idle,
          ProcessingState.loading: AudioProcessingState.loading,
          ProcessingState.buffering: AudioProcessingState.buffering,
          ProcessingState.ready: AudioProcessingState.ready,
          ProcessingState.completed: AudioProcessingState.completed,
        }[_player.processingState]!,
        playing: _player.playing,
        updatePosition: _player.position,
      ));
    });
  }

  Future<void> playFile(String path, String title) async {
    mediaItem.add(MediaItem(id: path, title: title));
    await _player.setFilePath(path);
    await _player.play();
  }

  @override
  Future<void> play() => _player.play();

  @override
  Future<void> pause() => _player.pause();

  @override
  Future<void> stop() async {
    await _player.stop();
    await super.stop();
  }

  @override
  Future<void> seek(Duration position) => _player.seek(position);
}
```

---

## lib/core/audio/audio_controller.dart

```dart
import 'audio_service_holder.dart';

class AudioController {
  Future<void> playFile(String path, String title) =>
      audioHandler.playFile(path, title);
  Future<void> pause() => audioHandler.pause();
  Future<void> stop() => audioHandler.stop();
  void dispose() {}
}
```

---

## lib/core/brand/brand_attribution.dart

```dart
import 'package:flutter/material.dart';
import '../../l10n/app_localizations.dart';

class BrandAttribution extends StatelessWidget {
  const BrandAttribution({super.key});

  @override
  Widget build(BuildContext context) {
    final l = AppLocalizations.of(context)!;
    return Text(
      l.brandLine,
      textAlign: TextAlign.center,
      style: Theme.of(context).textTheme.bodySmall,
    );
  }
}
```

---

## lib/core/panchang/location_service.dart

```dart
import 'package:geolocator/geolocator.dart';

class AppLocation {
  final double lat;
  final double lng;
  final bool isFallback;
  const AppLocation(this.lat, this.lng, {this.isFallback = false});
}

class LocationService {
  // Bengaluru fallback, used when permission is denied or GPS is off.
  static const _bengaluru = AppLocation(12.9716, 77.5946, isFallback: true);

  static Future<AppLocation> current() async {
    try {
      var perm = await Geolocator.checkPermission();
      if (perm == LocationPermission.denied) {
        perm = await Geolocator.requestPermission();
      }
      if (perm == LocationPermission.denied ||
          perm == LocationPermission.deniedForever) {
        return _bengaluru;
      }
      if (!await Geolocator.isLocationServiceEnabled()) {
        return _bengaluru;
      }
      final pos = await Geolocator.getCurrentPosition(
        locationSettings: const LocationSettings(
          accuracy: LocationAccuracy.low,
          timeLimit: Duration(seconds: 8),
        ),
      );
      return AppLocation(pos.latitude, pos.longitude);
    } catch (_) {
      return _bengaluru;
    }
  }
}
```

---

## lib/core/panchang/sun_times.dart

```dart
import 'dart:math';

class SunTimes {
  final DateTime sunrise;
  final DateTime sunset;
  const SunTimes(this.sunrise, this.sunset);
}

class SunCalculator {
  static double _rad(double d) => d * pi / 180;
  static double _deg(double r) => r * 180 / pi;

  static SunTimes compute(DateTime date, double lat, double lng) {
    final n = date.toUtc().difference(DateTime.utc(2000, 1, 1, 12)).inDays.toDouble();
    final jStar = n - lng / 360;

    final m = (357.5291 + 0.98560028 * jStar) % 360;
    final c = 1.9148 * sin(_rad(m)) + 0.02 * sin(_rad(2 * m)) + 0.0003 * sin(_rad(3 * m));
    final lambda = (m + c + 180 + 102.9372) % 360;
    final jTransit = 2451545.0 + jStar + 0.0053 * sin(_rad(m)) - 0.0069 * sin(_rad(2 * lambda));

    final sinDec = sin(_rad(lambda)) * sin(_rad(23.4397));
    final dec = asin(sinDec);
    const zenith = 90.833;
    final cosW = (cos(_rad(zenith)) - sin(_rad(lat)) * sinDec) /
        (cos(_rad(lat)) * cos(dec));

    if (cosW > 1 || cosW < -1) {
      final fallback = DateTime(date.year, date.month, date.day, 6);
      return SunTimes(fallback, fallback.add(const Duration(hours: 12)));
    }

    final w = _deg(acos(cosW));
    final jRise = jTransit - w / 360;
    final jSet = jTransit + w / 360;

    DateTime toLocal(double j) {
      final ms = ((j - 2440587.5) * 86400000).round();
      return DateTime.fromMillisecondsSinceEpoch(ms, isUtc: true).toLocal();
    }

    return SunTimes(toLocal(jRise), toLocal(jSet));
  }
}
```

---

## lib/core/panchang/panchang_engine.dart

Approximate Meeus-based calculation. Validate against a printed panchang before release.

```dart
import 'dart:math';

class PanchangData {
  final int tithi;      // 1..30
  final int nakshatra;  // 1..27
  final bool isShukla;

  const PanchangData(this.tithi, this.nakshatra, this.isShukla);

  bool get isEkadashi => tithi == 11 || tithi == 26;
  bool get isPournami => tithi == 15;
  bool get isAmavasya => tithi == 30;
}

class PanchangEngine {
  static double _rad(double d) => d * pi / 180;
  static double _norm(double x) {
    final r = x % 360;
    return r < 0 ? r + 360 : r;
  }

  static double _days(DateTime utc) {
    final j2000 = DateTime.utc(2000, 1, 1, 12);
    return utc.difference(j2000).inMilliseconds / 86400000.0;
  }

  static double _sunLon(double d) {
    final m = _norm(357.529 + 0.98560028 * d);
    final l = _norm(280.459 + 0.98564736 * d);
    return _norm(l + 1.915 * sin(_rad(m)) + 0.020 * sin(_rad(2 * m)));
  }

  static double _moonLon(double d) {
    final l = _norm(218.316 + 13.176396 * d);
    final m = _norm(134.963 + 13.064993 * d);
    return _norm(l + 6.289 * sin(_rad(m)));
  }

  static PanchangData at(DateTime moment) {
    final d = _days(moment.toUtc());
    final sun = _sunLon(d);
    final moon = _moonLon(d);
    final diff = _norm(moon - sun);
    final tithi = (diff / 12).floor() + 1;
    final nakshatra = (moon / (360 / 27)).floor() + 1;
    return PanchangData(tithi, nakshatra, tithi <= 15);
  }
}

class RahuKaal {
  // Weekday slot (1/8 of daylight): Mon=2, Tue=7, Wed=5, Thu=6, Fri=4, Sat=3, Sun=8
  static const _slot = {
    DateTime.monday: 2,
    DateTime.tuesday: 7,
    DateTime.wednesday: 5,
    DateTime.thursday: 6,
    DateTime.friday: 4,
    DateTime.saturday: 3,
    DateTime.sunday: 8,
  };

  static (DateTime, DateTime) compute(DateTime sunrise, DateTime sunset, int weekday) {
    final period = sunset.difference(sunrise) ~/ 8;
    final start = sunrise.add(period * (_slot[weekday]! - 1));
    return (start, start.add(period));
  }
}
```

---

## lib/data/db/app_database.dart

Version 2 adds the playlist table, with an upgrade path for phones that already have version 1.

```dart
import 'package:path/path.dart';
import 'package:sqflite/sqflite.dart';

class AppDatabase {
  static Database? _db;

  static Future<Database> get instance async {
    if (_db != null) return _db!;
    final dir = await getDatabasesPath();
    _db = await openDatabase(
      join(dir, 'pooja_planner.db'),
      version: 2,
      onCreate: (db, version) async {
        await _createNotes(db);
        await _createPlaylist(db);
      },
      onUpgrade: (db, oldVersion, newVersion) async {
        if (oldVersion < 2) {
          await _createPlaylist(db);
        }
      },
    );
    return _db!;
  }

  static Future<void> _createNotes(Database db) async {
    await db.execute('''
      CREATE TABLE notes (
        id          TEXT PRIMARY KEY,
        target_date TEXT NOT NULL,
        category    TEXT NOT NULL CHECK (category IN ('pooja_samagri','groceries','task')),
        body        TEXT NOT NULL,
        done        INTEGER NOT NULL DEFAULT 0,
        updated_at  INTEGER NOT NULL
      )
    ''');
    await db.execute('CREATE INDEX idx_notes_date ON notes(target_date)');
  }

  static Future<void> _createPlaylist(Database db) async {
    await db.execute('''
      CREATE TABLE playlist_tracks (
        id       TEXT PRIMARY KEY,
        title    TEXT NOT NULL,
        kind     TEXT NOT NULL CHECK (kind IN ('stotram','aarti')),
        language TEXT NOT NULL CHECK (language IN ('te','sa')),
        path     TEXT NOT NULL
      )
    ''');
  }
}
```

---

## lib/data/repositories/notes_repo.dart

```dart
import 'package:sqflite/sqflite.dart';
import '../db/app_database.dart';

class Note {
  final String id;
  final String targetDate; // 'YYYY-MM-DD'
  final String category;   // pooja_samagri | groceries | task
  final String body;
  final bool done;

  Note({
    required this.id,
    required this.targetDate,
    required this.category,
    required this.body,
    this.done = false,
  });

  Map<String, Object?> toMap() => {
        'id': id,
        'target_date': targetDate,
        'category': category,
        'body': body,
        'done': done ? 1 : 0,
        'updated_at': DateTime.now().millisecondsSinceEpoch,
      };

  factory Note.fromMap(Map<String, Object?> m) => Note(
        id: m['id'] as String,
        targetDate: m['target_date'] as String,
        category: m['category'] as String,
        body: m['body'] as String,
        done: (m['done'] as int) == 1,
      );
}

class NotesRepo {
  Future<void> add(Note note) async {
    final db = await AppDatabase.instance;
    await db.insert('notes', note.toMap(),
        conflictAlgorithm: ConflictAlgorithm.replace);
  }

  Future<List<Note>> forDate(String targetDate) async {
    final db = await AppDatabase.instance;
    final rows = await db.query(
      'notes',
      where: 'target_date = ?',
      whereArgs: [targetDate],
      orderBy: 'updated_at ASC',
    );
    return rows.map(Note.fromMap).toList();
  }

  Future<Set<String>> datesWithNotes(String fromDate, String toDate) async {
    final db = await AppDatabase.instance;
    final rows = await db.rawQuery(
      'SELECT DISTINCT target_date FROM notes WHERE target_date BETWEEN ? AND ?',
      [fromDate, toDate],
    );
    return rows.map((r) => r['target_date'] as String).toSet();
  }

  Future<void> toggleDone(String id, bool done) async {
    final db = await AppDatabase.instance;
    await db.update(
      'notes',
      {'done': done ? 1 : 0, 'updated_at': DateTime.now().millisecondsSinceEpoch},
      where: 'id = ?',
      whereArgs: [id],
    );
  }

  Future<void> delete(String id) async {
    final db = await AppDatabase.instance;
    await db.delete('notes', where: 'id = ?', whereArgs: [id]);
  }
}
```

---

## lib/data/repositories/playlist_repo.dart

```dart
import 'package:sqflite/sqflite.dart';
import '../db/app_database.dart';

class Track {
  final String id;
  final String title;
  final String kind;     // stotram | aarti
  final String language; // te | sa
  final String path;

  Track({
    required this.id,
    required this.title,
    required this.kind,
    required this.language,
    required this.path,
  });

  Map<String, Object?> toMap() => {
        'id': id,
        'title': title,
        'kind': kind,
        'language': language,
        'path': path,
      };

  factory Track.fromMap(Map<String, Object?> m) => Track(
        id: m['id'] as String,
        title: m['title'] as String,
        kind: m['kind'] as String,
        language: m['language'] as String,
        path: m['path'] as String,
      );
}

class PlaylistRepo {
  Future<void> add(Track t) async {
    final db = await AppDatabase.instance;
    await db.insert('playlist_tracks', t.toMap(),
        conflictAlgorithm: ConflictAlgorithm.replace);
  }

  Future<List<Track>> all() async {
    final db = await AppDatabase.instance;
    final rows = await db.query('playlist_tracks', orderBy: 'title ASC');
    return rows.map(Track.fromMap).toList();
  }

  Future<void> delete(String id) async {
    final db = await AppDatabase.instance;
    await db.delete('playlist_tracks', where: 'id = ?', whereArgs: [id]);
  }
}
```

---

## lib/features/splash/splash_screen.dart

```dart
import 'dart:async';
import 'package:flutter/material.dart';
import '../home/home_screen.dart';
import '../../core/brand/brand_attribution.dart';

class SplashScreen extends StatefulWidget {
  const SplashScreen({super.key});

  @override
  State<SplashScreen> createState() => _SplashScreenState();
}

class _SplashScreenState extends State<SplashScreen> {
  @override
  void initState() {
    super.initState();
    Timer(const Duration(seconds: 2), () {
      if (!mounted) return;
      Navigator.of(context).pushReplacement(
        MaterialPageRoute(builder: (_) => const HomeScreen()),
      );
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: const Color(0xFFFFF4E0),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            const Icon(Icons.self_improvement, size: 96, color: Color(0xFFFF9933)),
            const SizedBox(height: 16),
            Text('Daily Pooja Planner',
                style: Theme.of(context).textTheme.headlineMedium),
            const SizedBox(height: 48),
            const BrandAttribution(),
          ],
        ),
      ),
    );
  }
}
```

---

## lib/features/home/home_screen.dart

Merged version: calendar, note dots, Panchang details, and navigation to Notebook, Playlist, Weekly Guide, and Settings.

```dart
import 'package:flutter/material.dart';
import 'package:table_calendar/table_calendar.dart';
import '../../core/brand/brand_attribution.dart';
import '../../core/panchang/location_service.dart';
import '../../core/panchang/panchang_engine.dart';
import '../../core/panchang/sun_times.dart';
import '../../data/repositories/notes_repo.dart';
import '../../l10n/app_localizations.dart';
import '../guide/weekly_guide_screen.dart';
import '../notebook/notebook_screen.dart';
import '../playlist/playlist_screen.dart';
import '../settings/settings_screen.dart';

class HomeScreen extends StatefulWidget {
  const HomeScreen({super.key});

  @override
  State<HomeScreen> createState() => _HomeScreenState();
}

class _HomeScreenState extends State<HomeScreen> {
  final _repo = NotesRepo();
  DateTime _focusedDay = DateTime.now();
  DateTime? _selectedDay = DateTime.now();
  final Set<DateTime> _daysWithNotes = {};
  PanchangData? _panchang;
  SunTimes? _sun;
  AppLocation? _loc;

  @override
  void initState() {
    super.initState();
    _loadNoteDates();
    _loadPanchang();
  }

  String _key(DateTime d) =>
      '${d.year}-${d.month.toString().padLeft(2, '0')}-${d.day.toString().padLeft(2, '0')}';

  Future<void> _loadNoteDates() async {
    final from = DateTime(_focusedDay.year, _focusedDay.month - 1, 1);
    final to = DateTime(_focusedDay.year, _focusedDay.month + 2, 0);
    final dates = await _repo.datesWithNotes(_key(from), _key(to));
    if (!mounted) return;
    setState(() {
      _daysWithNotes
        ..clear()
        ..addAll(dates.map(DateTime.parse));
    });
  }

  Future<void> _loadPanchang() async {
    _loc ??= await LocationService.current();
    final day = _selectedDay ?? DateTime.now();
    final sun = SunCalculator.compute(day, _loc!.lat, _loc!.lng);
    final p = PanchangEngine.at(sun.sunrise);
    if (!mounted) return;
    setState(() {
      _sun = sun;
      _panchang = p;
    });
  }

  bool _hasNote(DateTime day) => _daysWithNotes.any((d) => isSameDay(d, day));

  @override
  Widget build(BuildContext context) {
    final l = AppLocalizations.of(context)!;
    final locale = Localizations.localeOf(context).languageCode;
    return Scaffold(
      appBar: AppBar(
        title: Text(l.appTitle),
        actions: [
          IconButton(
            icon: const Icon(Icons.queue_music),
            onPressed: () => Navigator.of(context).push(
              MaterialPageRoute(builder: (_) => const PlaylistScreen()),
            ),
          ),
          IconButton(
            icon: const Icon(Icons.menu_book),
            onPressed: () => Navigator.of(context).push(
              MaterialPageRoute(
                builder: (_) => WeeklyGuideScreen(lang: locale),
              ),
            ),
          ),
          IconButton(
            icon: const Icon(Icons.settings),
            onPressed: () => Navigator.of(context).push(
              MaterialPageRoute(builder: (_) => const SettingsScreen()),
            ),
          ),
        ],
      ),
      body: Column(
        children: [
          TableCalendar(
            firstDay: DateTime.utc(2020, 1, 1),
            lastDay: DateTime.utc(2035, 12, 31),
            focusedDay: _focusedDay,
            selectedDayPredicate: (day) => isSameDay(_selectedDay, day),
            onDaySelected: (selected, focused) {
              setState(() {
                _selectedDay = selected;
                _focusedDay = focused;
              });
              _loadPanchang();
              Navigator.of(context)
                  .push(MaterialPageRoute(
                    builder: (_) => NotebookScreen(date: selected),
                  ))
                  .then((_) => _loadNoteDates());
            },
            onPageChanged: (focused) {
              _focusedDay = focused;
              _loadNoteDates();
            },
            calendarBuilders: CalendarBuilders(
              markerBuilder: (context, day, events) {
                if (!_hasNote(day)) return null;
                return Positioned(
                  bottom: 4,
                  child: Container(
                    width: 6,
                    height: 6,
                    decoration: const BoxDecoration(
                      color: Color(0xFFFF9933),
                      shape: BoxShape.circle,
                    ),
                  ),
                );
              },
            ),
          ),
          const Divider(),
          Expanded(
            child: ListView(
              padding: const EdgeInsets.all(16),
              children: [
                if (_panchang != null) ...[
                  Text('Tithi: ${_panchang!.tithi}'),
                  Text('Nakshatra: ${_panchang!.nakshatra}'),
                  if (_panchang!.isEkadashi) const Text('Ekadashi'),
                  if (_panchang!.isPournami) const Text('Pournami'),
                  if (_panchang!.isAmavasya) const Text('Amavasya'),
                ],
                if (_sun != null && _selectedDay != null) ...[
                  Text('Sunrise: ${_sun!.sunrise.hour}:${_sun!.sunrise.minute.toString().padLeft(2, '0')}'),
                  Text('Sunset: ${_sun!.sunset.hour}:${_sun!.sunset.minute.toString().padLeft(2, '0')}'),
                  Builder(builder: (_) {
                    final (start, end) = RahuKaal.compute(
                        _sun!.sunrise, _sun!.sunset, _selectedDay!.weekday);
                    return Text(
                        'Rahu Kaal: ${start.hour}:${start.minute.toString().padLeft(2, '0')} - ${end.hour}:${end.minute.toString().padLeft(2, '0')}');
                  }),
                ],
              ],
            ),
          ),
        ],
      ),
      bottomNavigationBar: const Padding(
        padding: EdgeInsets.all(8),
        child: BrandAttribution(),
      ),
    );
  }
}
```

---

## lib/features/notebook/notebook_screen.dart

```dart
import 'package:flutter/material.dart';
import 'package:uuid/uuid.dart';
import '../../data/repositories/notes_repo.dart';
import '../../l10n/app_localizations.dart';

class NotebookScreen extends StatefulWidget {
  final DateTime date;
  const NotebookScreen({super.key, required this.date});

  @override
  State<NotebookScreen> createState() => _NotebookScreenState();
}

class _NotebookScreenState extends State<NotebookScreen> {
  final _repo = NotesRepo();
  final _controller = TextEditingController();
  String _category = 'task';
  List<Note> _notes = [];

  String get _dateKey =>
      '${widget.date.year}-${widget.date.month.toString().padLeft(2, '0')}-${widget.date.day.toString().padLeft(2, '0')}';

  @override
  void initState() {
    super.initState();
    _load();
  }

  Future<void> _load() async {
    final notes = await _repo.forDate(_dateKey);
    if (mounted) setState(() => _notes = notes);
  }

  Future<void> _add() async {
    final text = _controller.text.trim();
    if (text.isEmpty) return;
    await _repo.add(Note(
      id: const Uuid().v4(),
      targetDate: _dateKey,
      category: _category,
      body: text,
    ));
    _controller.clear();
    _load();
  }

  String _categoryLabel(AppLocalizations l, String key) {
    switch (key) {
      case 'pooja_samagri':
        return l.categoryPoojaSamagri;
      case 'groceries':
        return l.categoryGroceries;
      default:
        return l.categoryTask;
    }
  }

  @override
  Widget build(BuildContext context) {
    final l = AppLocalizations.of(context)!;
    return Scaffold(
      appBar: AppBar(title: Text(_dateKey)),
      body: Column(
        children: [
          Padding(
            padding: const EdgeInsets.all(12),
            child: Column(
              children: [
                TextField(
                  controller: _controller,
                  decoration: InputDecoration(
                    hintText: l.notebookHint,
                    border: const OutlineInputBorder(),
                  ),
                  onSubmitted: (_) => _add(),
                ),
                const SizedBox(height: 8),
                Row(
                  children: [
                    Expanded(
                      child: DropdownButton<String>(
                        isExpanded: true,
                        value: _category,
                        items: ['pooja_samagri', 'groceries', 'task']
                            .map((k) => DropdownMenuItem(
                                  value: k,
                                  child: Text(_categoryLabel(l, k)),
                                ))
                            .toList(),
                        onChanged: (v) => setState(() => _category = v!),
                      ),
                    ),
                    const SizedBox(width: 8),
                    FilledButton.icon(
                      onPressed: _add,
                      icon: const Icon(Icons.add),
                      label: Text(l.addNote),
                    ),
                  ],
                ),
              ],
            ),
          ),
          Expanded(
            child: ListView.builder(
              itemCount: _notes.length,
              itemBuilder: (context, i) {
                final n = _notes[i];
                return CheckboxListTile(
                  value: n.done,
                  title: Text(n.body),
                  subtitle: Text(_categoryLabel(l, n.category)),
                  onChanged: (v) async {
                    await _repo.toggleDone(n.id, v ?? false);
                    _load();
                  },
                  secondary: IconButton(
                    icon: const Icon(Icons.delete_outline),
                    onPressed: () async {
                      await _repo.delete(n.id);
                      _load();
                    },
                  ),
                );
              },
            ),
          ),
        ],
      ),
    );
  }
}
```

---

## lib/features/playlist/playlist_screen.dart

```dart
import 'package:file_picker/file_picker.dart';
import 'package:flutter/material.dart';
import 'package:uuid/uuid.dart';
import '../../core/audio/audio_controller.dart';
import '../../data/repositories/playlist_repo.dart';
import '../../l10n/app_localizations.dart';

class PlaylistScreen extends StatefulWidget {
  const PlaylistScreen({super.key});

  @override
  State<PlaylistScreen> createState() => _PlaylistScreenState();
}

class _PlaylistScreenState extends State<PlaylistScreen> {
  final _repo = PlaylistRepo();
  final _audio = AudioController();
  List<Track> _tracks = [];
  String? _playingId;

  @override
  void initState() {
    super.initState();
    _load();
  }

  Future<void> _load() async {
    final t = await _repo.all();
    if (mounted) setState(() => _tracks = t);
  }

  Future<void> _upload() async {
    final result = await FilePicker.platform.pickFiles(
      type: FileType.audio,
      allowMultiple: true,
    );
    if (result == null) return;
    for (final f in result.files) {
      if (f.path == null) continue;
      await _repo.add(Track(
        id: const Uuid().v4(),
        title: f.name,
        kind: 'stotram',
        language: 'te',
        path: f.path!,
      ));
    }
    _load();
  }

  Future<void> _play(Track t) async {
    await _audio.playFile(t.path, t.title);
    setState(() => _playingId = t.id);
  }

  @override
  Widget build(BuildContext context) {
    final l = AppLocalizations.of(context)!;
    return Scaffold(
      appBar: AppBar(title: Text(l.playlistTitle)),
      floatingActionButton: FloatingActionButton.extended(
        onPressed: _upload,
        icon: const Icon(Icons.upload_file),
        label: Text(l.uploadAudio),
      ),
      body: _tracks.isEmpty
          ? Center(child: Text(l.playlistEmpty))
          : ListView.builder(
              itemCount: _tracks.length,
              itemBuilder: (context, i) {
                final t = _tracks[i];
                final playing = _playingId == t.id;
                return ListTile(
                  leading: Icon(playing ? Icons.graphic_eq : Icons.music_note),
                  title: Text(t.title),
                  subtitle: Text(t.kind),
                  trailing: Row(
                    mainAxisSize: MainAxisSize.min,
                    children: [
                      IconButton(
                        icon: const Icon(Icons.play_arrow),
                        onPressed: () => _play(t),
                      ),
                      IconButton(
                        icon: const Icon(Icons.stop),
                        onPressed: () async {
                          await _audio.stop();
                          setState(() => _playingId = null);
                        },
                      ),
                      IconButton(
                        icon: const Icon(Icons.delete_outline),
                        onPressed: () async {
                          await _repo.delete(t.id);
                          _load();
                        },
                      ),
                    ],
                  ),
                );
              },
            ),
    );
  }
}
```

---

## assets/data/weekly_guide.json

```json
{
  "days": [
    {
      "weekday": 1,
      "deity": { "te": "సూర్య భగవానుడు", "en": "Surya Bhagavan", "kn": "ಸೂರ್ಯ ಭಗವಾನ್" },
      "color": { "te": "ఎరుపు", "en": "Red", "kn": "ಕೆಂಪು" },
      "shloka": { "te": "ఓం ఆదిత్యాయ నమః", "en": "Om Adityaya Namah", "kn": "ಓಂ ಆದಿತ್ಯಾಯ ನಮಃ" }
    },
    {
      "weekday": 2,
      "deity": { "te": "చంద్ర భగవానుడు", "en": "Chandra Bhagavan", "kn": "ಚಂದ್ರ ಭಗವಾನ್" },
      "color": { "te": "తెలుపు", "en": "White", "kn": "ಬಿಳಿ" },
      "shloka": { "te": "ఓం చంద్రాయ నమః", "en": "Om Chandraya Namah", "kn": "ಓಂ ಚಂದ್ರಾಯ ನಮಃ" }
    },
    {
      "weekday": 3,
      "deity": { "te": "హనుమంతుడు", "en": "Hanuman", "kn": "ಹನುಮಂತ" },
      "color": { "te": "ఎరుపు", "en": "Red", "kn": "ಕೆಂಪು" },
      "shloka": { "te": "ఓం హనుమతే నమః", "en": "Om Hanumate Namah", "kn": "ಓಂ ಹನುಮತೇ ನಮಃ" }
    },
    {
      "weekday": 4,
      "deity": { "te": "బుధ భగవానుడు", "en": "Budha Bhagavan", "kn": "ಬುಧ ಭಗವಾನ್" },
      "color": { "te": "ఆకుపచ్చ", "en": "Green", "kn": "ಹಸಿರು" },
      "shloka": { "te": "ఓం బుధాయ నమః", "en": "Om Budhaya Namah", "kn": "ಓಂ ಬುಧಾಯ ನಮಃ" }
    },
    {
      "weekday": 5,
      "deity": { "te": "బృహస్పతి", "en": "Brihaspati", "kn": "ಬೃಹಸ್ಪತಿ" },
      "color": { "te": "పసుపు", "en": "Yellow", "kn": "ಹಳದಿ" },
      "shloka": { "te": "ఓం బృహస్పతయే నమః", "en": "Om Brihaspataye Namah", "kn": "ಓಂ ಬೃಹಸ್ಪತಯೇ ನಮಃ" }
    },
    {
      "weekday": 6,
      "deity": { "te": "లక్ష్మీ దేవి", "en": "Lakshmi Devi", "kn": "ಲಕ್ಷ್ಮೀ ದೇವಿ" },
      "color": { "te": "తెలుపు", "en": "White", "kn": "ಬಿಳಿ" },
      "shloka": { "te": "ఓం మహాలక్ష్మ్యై నమః", "en": "Om Mahalakshmyai Namah", "kn": "ಓಂ ಮಹಾಲಕ್ಷ್ಮ್ಯೈ ನಮಃ" }
    },
    {
      "weekday": 7,
      "deity": { "te": "శని భగవానుడు", "en": "Shani Bhagavan", "kn": "ಶನಿ ಭಗವಾನ್" },
      "color": { "te": "నలుపు", "en": "Black", "kn": "ಕಪ್ಪು" },
      "shloka": { "te": "ఓం శనైశ్చరాయ నమః", "en": "Om Shanaishcharaya Namah", "kn": "ಓಂ ಶನೈಶ್ಚರಾಯ ನಮಃ" }
    }
  ],
  "gayatri": {
    "te": "ఓం భూర్భువః స్వః। తత్సవితుర్వరేణ్యం। భర్గో దేవస్య ధీమహి। ధియో యో నః ప్రచోదయాత్॥",
    "en": "Om Bhur Bhuvah Svah, Tat Savitur Varenyam, Bhargo Devasya Dhimahi, Dhiyo Yo Nah Prachodayat.",
    "kn": "ಓಂ ಭೂರ್ಭುವಃ ಸ್ವಃ। ತತ್ಸವಿತುರ್ವರೇಣ್ಯಂ। ಭರ್ಗೋ ದೇವಸ್ಯ ಧೀಮಹಿ। ಧಿಯೋ ಯೋ ನಃ ಪ್ರಚೋದಯಾತ್॥"
  }
}
```

---

## lib/features/guide/guide_card.dart

```dart
import 'package:flutter/material.dart';
import '../../core/brand/brand_attribution.dart';

class GuideCard extends StatelessWidget {
  final Map<String, dynamic> day;
  final String lang; // te | en | kn

  const GuideCard({super.key, required this.day, required this.lang});

  @override
  Widget build(BuildContext context) {
    final deity = (day['deity'] as Map)[lang] as String;
    final color = (day['color'] as Map)[lang] as String;
    final shloka = (day['shloka'] as Map)[lang] as String;

    return Card(
      margin: const EdgeInsets.all(16),
      child: Padding(
        padding: const EdgeInsets.all(16),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            Text(deity, style: Theme.of(context).textTheme.titleLarge),
            const SizedBox(height: 8),
            Text(color),
            const SizedBox(height: 12),
            Text(shloka, style: Theme.of(context).textTheme.bodyLarge),
            const SizedBox(height: 16),
            const Align(
              alignment: Alignment.centerRight,
              child: BrandAttribution(),
            ),
          ],
        ),
      ),
    );
  }
}
```

---

## lib/features/guide/weekly_guide_screen.dart

Requires `assets/audio/gayatri.mp3`, which you supply yourself.

```dart
import 'dart:convert';
import 'package:flutter/material.dart';
import 'package:flutter/services.dart';
import 'package:just_audio/just_audio.dart';
import '../../l10n/app_localizations.dart';
import 'guide_card.dart';

class WeeklyGuideScreen extends StatefulWidget {
  final String lang;
  const WeeklyGuideScreen({super.key, required this.lang});

  @override
  State<WeeklyGuideScreen> createState() => _WeeklyGuideScreenState();
}

class _WeeklyGuideScreenState extends State<WeeklyGuideScreen> {
  Map<String, dynamic>? _data;
  final _player = AudioPlayer();

  @override
  void initState() {
    super.initState();
    _load();
  }

  Future<void> _load() async {
    final raw = await rootBundle.loadString('assets/data/weekly_guide.json');
    setState(() => _data = jsonDecode(raw) as Map<String, dynamic>);
  }

  @override
  void dispose() {
    _player.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    final l = AppLocalizations.of(context)!;
    if (_data == null) {
      return const Scaffold(body: Center(child: CircularProgressIndicator()));
    }
    final today = DateTime.now().weekday % 7 + 1; // Sun=1..Sat=7
    final day = (_data!['days'] as List)
        .cast<Map<String, dynamic>>()
        .firstWhere((d) => d['weekday'] == today);

    return Scaffold(
      appBar: AppBar(title: Text(l.weeklyGuideTitle)),
      body: ListView(
        children: [
          GuideCard(day: day, lang: widget.lang),
          Padding(
            padding: const EdgeInsets.symmetric(horizontal: 16),
            child: FilledButton.icon(
              icon: const Icon(Icons.play_arrow),
              label: Text(l.gayatriMantra),
              onPressed: () async {
                await _player.setAsset('assets/audio/gayatri.mp3');
                await _player.play();
              },
            ),
          ),
          Padding(
            padding: const EdgeInsets.all(16),
            child: Text(
              (_data!['gayatri'] as Map)[widget.lang] as String,
              style: Theme.of(context).textTheme.bodyLarge,
            ),
          ),
        ],
      ),
    );
  }
}
```

---

## lib/features/settings/settings_screen.dart

```dart
import 'package:flutter/material.dart';
import '../../core/brand/brand_attribution.dart';
import '../../l10n/app_localizations.dart';
import '../../main.dart';

class SettingsScreen extends StatelessWidget {
  const SettingsScreen({super.key});

  @override
  Widget build(BuildContext context) {
    final l = AppLocalizations.of(context)!;
    return Scaffold(
      appBar: AppBar(title: Text(l.appTitle)),
      body: ListView(
        children: [
          ListTile(
            leading: const Icon(Icons.language),
            title: const Text('Language / భాష / ಭಾಷೆ'),
            trailing: DropdownButton<Locale>(
              value: Localizations.localeOf(context),
              items: const [
                DropdownMenuItem(value: Locale('te'), child: Text('తెలుగు')),
                DropdownMenuItem(value: Locale('en'), child: Text('English')),
                DropdownMenuItem(value: Locale('kn'), child: Text('ಕನ್ನಡ')),
              ],
              onChanged: (locale) {
                if (locale != null) {
                  PoojaPlannerApp.of(context)?.setLocale(locale);
                }
              },
            ),
          ),
          const Divider(),
          const Padding(
            padding: EdgeInsets.all(24),
            child: BrandAttribution(),
          ),
        ],
      ),
    );
  }
}
```

---

## android/app/src/main/AndroidManifest.xml

Add these inside `<manifest>`, above `<application>`:

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.READ_MEDIA_AUDIO" />
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE"
    android:maxSdkVersion="32" />
<uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
<uses-permission android:name="android.permission.FOREGROUND_SERVICE_MEDIA_PLAYBACK" />
<uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
```

Add these inside `<application>`, after the `<activity>` element:

```xml
<service
    android:name="com.ryanheise.audioservice.AudioService"
    android:foregroundServiceType="mediaPlayback"
    android:exported="true">
    <intent-filter>
        <action android:name="android.media.browse.MediaBrowserService" />
    </intent-filter>
</service>
<receiver
    android:name="com.ryanheise.audioservice.MediaButtonReceiver"
    android:exported="true">
    <intent-filter>
        <action android:name="android.intent.action.MEDIA_BUTTON" />
    </intent-filter>
</receiver>
```

---

## Still to do

- Add `assets/audio/gayatri.mp3`, your own recording.
- Add the Telugu and Kannada font files under `assets/fonts/`, or remove those font entries from `pubspec.yaml`.
- Check the Panchang output against a printed panchang before release.
- Check the Kannada and Gayatri translations with a native reader.
