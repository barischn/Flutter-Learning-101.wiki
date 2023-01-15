## **Theme Dark and Light**

Material App üzerinde, theme belirlerken Sistem'in temasını otomatik almasını istiyorsak aşağıdaki komut kullanılır.

`MaterialApp(
      theme: ThemeData(
        brightness: Brightness.light,
        /* light theme settings */
      ),
      darkTheme: ThemeData(
        brightness: Brightness.dark,
        /* dark theme settings */
      ),
      themeMode: ThemeMode.system,
      /* ThemeMode.system to follow system theme, 
         ThemeMode.light for light theme, 
         ThemeMode.dark for dark theme
      */
    );`

## **Debug Etiketinin Kaldırılması**

Debug etiketini kaldırmak için aşağıdaki komut kullanılır.

`MaterialApp(
      debugShowCheckedModeBanner: false,
    );`

