<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0b1120,50:1e293b,100:0284c7&height=190&section=header&text=%D0%A1%D0%B0%D0%B7%D0%B0%D0%BD%D0%BE%D0%B2%D0%B8%D1%87%20%D0%A2%D0%B8%D0%BC%D0%BE%D1%84%D0%B5%D0%B9&fontSize=44&fontColor=f8fafc&fontAlignY=38&desc=%D0%A1%D0%BF%D0%B5%D1%86%D0%B8%D0%B0%D0%BB%D0%B8%D1%81%D1%82%20%D0%BF%D0%BE%20%D0%B8%D0%BD%D1%84%D0%BE%D1%80%D0%BC%D0%B0%D1%86%D0%B8%D0%BE%D0%BD%D0%BD%D0%BE%D0%B9%20%D0%B1%D0%B5%D0%B7%D0%BE%D0%BF%D0%B0%D1%81%D0%BD%D0%BE%D1%81%D1%82%D0%B8%20%E2%80%A2%20C%2FC%2B%2B%20%E2%80%A2%20Linux%20%E2%80%A2%20Web%20Security&descAlignY=62&descSize=16" width="100%" alt="Сазанович Тимофей — Специалист по информационной безопасности" />

  <br />

  <a href="https://timka111.github.io/Timka111/">
    <img src="https://img.shields.io/badge/Интерактивный_сайт--резюме-0ea5e9?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Сайт-резюме" />
  </a>
  <a href="mailto:20080320tim@gmail.com">
    <img src="https://img.shields.io/badge/20080320tim@gmail.com-1e293b?style=for-the-badge&logo=gmail&logoColor=38bdf8" alt="Email" />
  </a>
  <a href="https://t.me/+375333630802">
    <img src="https://img.shields.io/badge/+375--33--363--08--02-1e293b?style=for-the-badge&logo=telegram&logoColor=38bdf8" alt="Telegram" />
  </a>
  <img src="https://img.shields.io/badge/Минск,_Беларусь-1e293b?style=for-the-badge&logo=openstreetmap&logoColor=38bdf8" alt="Минск, Беларусь" />
</div>

---

## 👤 О себе и профессиональный профиль

Специалист по **информационной безопасности** с хорошей технической базой, объединяющей системное программирование (**C/C++**), компьютерные сети, работу в **ОС Linux** и веб-разработку.

- **ОС Linux и CLI:** уверенная работа в терминале (`Bash/Zsh`), написание скриптов автоматизации, управление правами доступа (`chmod`, `chown`, `ACL`), работа со службами `systemd` и настройка безопасности ОС.
- **Сети и анализ трафика:** модели OSI и TCP/IP, DNS, HTTP/HTTPS, TLS/SSL; захват и разбор пакетов (`Wireshark`, `tcpdump`), настройка файрволов (`iptables`, `ufw`) и аудит портов (`Nmap`).
- **Системное программирование (C / C++):** опыт разработки на `C` и современном `C++20` — RAII, многопоточность (`std::jthread`, `std::stop_token`), отделение логики в библиотеки (`CMake`), системные API **POSIX / Win32** (работа с ФС, CSPRNG, защита от симлинк-атак, очистка буферов памяти `explicit_bzero` / `SecureZeroMemory`), отладка (`GDB`, `Valgrind`) и GUI (`Dear ImGui`, `Qt`).
- **Веб-безопасность и Front-End:** знание `HTML5`, `CSS3`, `DOM` и `JavaScript` помогает оценивать безопасность веб-приложений со стороны клиента по стандартам **OWASP** (`XSS`, `CSRF`, `Clickjacking`) и настраивать защитные HTTP-заголовки (`CSP`, `CORS`, `HSTS`).
- **Автоматизация на Python:** базовый синтаксис — скрипты для парсинга логов, HTTP-запросов и проверки конфигураций.

---

## 🚀 Избранные проекты (последние 3 репозитория)

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>🧹 <a href="https://github.com/Timka111/Secure-Wipe-Tool">Secure-Wipe-Tool</a></h3>
      <p>
        <img src="https://img.shields.io/badge/C%2B%2B20-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++20" />
        <img src="https://img.shields.io/badge/Dear_ImGui-0f172a?style=flat-square" alt="Dear ImGui" />
        <img src="https://img.shields.io/badge/OpenGL_3-5586A4?style=flat-square" alt="OpenGL 3" />
        <img src="https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white" alt="CMake" />
      </p>
      <p>Кроссплатформенное настольное приложение на C++20 для безопасной перезаписи и безвозвратного удаления файлов и каталогов под <b>Linux</b> и <b>Windows</b>.</p>
      <ul>
        <li>Отдельное ядро <code>swcore</code> + асинхронный движок на <code>std::jthread</code> / <code>std::stop_token</code>, профили перезаписи (вкл. <b>DoD 5220.22-M</b>) и верификация <code>SHA-256</code></li>
        <li>Системный CSPRNG (<code>getrandom</code> / <code>BCryptGenRandom</code>) и RAII-буферы с гарантированным занулением памяти (<code>explicit_bzero</code> / <code>SecureZeroMemory</code>)</li>
        <li>Защита от атак по симлинкам (<code>O_NOFOLLOW</code>, <code>lstat/fstat</code>) на Linux и очистка <b>NTFS ADS</b> на Windows + <code>PathGuard</code> и режим <code>Dry-Run</code></li>
      </ul>
    </td>
    <td width="33%" valign="top">
      <h3>🔍 <a href="https://github.com/Timka111/OSINT-Search">OSINT-Search</a></h3>
      <p>
        <img src="https://img.shields.io/badge/C%2B%2B20-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++20" />
        <img src="https://img.shields.io/badge/Dear_ImGui-0f172a?style=flat-square" alt="Dear ImGui" />
        <img src="https://img.shields.io/badge/DirectX_11-107C10?style=flat-square" alt="DirectX 11" />
        <img src="https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white" alt="CMake" />
      </p>
      <p>Нативное десктопное приложение для сбора и анализа информации из открытых источников (телефон, никнейм, email, домен/IP, Telegram, изображения).</p>
      <ul>
        <li>Движок <b>Cross-Source Correlation & Entity Resolution</b> (взаимное подтверждение ссылок, Keybase / Gravatar MD5)</li>
        <li>Многопоточный поиск никнеймов по <b>90+ площадкам и API</b></li>
        <li>Разбор номеров по <b>187 кодам ITU</b> и базам СНГ/РФ/РБ + проверка утечек (LeakCheck, HudsonRock)</li>
      </ul>
    </td>
    <td width="33%" valign="top">
      <h3>⚛️ <a href="https://github.com/Timka111/HeterojunctionLab">HeterojunctionLab</a></h3>
      <p>
        <img src="https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++" />
        <img src="https://img.shields.io/badge/Qt-41CD52?style=flat-square&logo=qt&logoColor=white" alt="Qt" />
        <img src="https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black" alt="C" />
        <img src="https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white" alt="CMake" />
      </p>
      <p>Кроссплатформенное приложение для численного расчёта параметров и визуализации энергетических зонных диаграмм полупроводниковых гетероструктур.</p>
      <ul>
        <li>Расчёт контактного потенциала φ₀, ширины ОПЗ и баланса потенциалов</li>
        <li>Интерактивные равновесные и изолированные зонные диаграммы с параболическим изгибом зон</li>
        <li>Отслеживание координат (x, E) в реальном времени и экспорт в PNG/JPG/BMP</li>
      </ul>
    </td>
  </tr>
</table>

---

## 🛡️ Ключевые компетенции в ИБ

<div align="center">
  <img src="https://img.shields.io/badge/Безопасность_приложений-0f172a?style=for-the-badge&logo=shield&logoColor=38bdf8" alt="AppSec" />
  <img src="https://img.shields.io/badge/Харденинг_Linux-0f172a?style=for-the-badge&logo=linux&logoColor=38bdf8" alt="Linux Hardening" />
  <img src="https://img.shields.io/badge/Анализ_сетевого_трафика-0f172a?style=for-the-badge&logo=wireshark&logoColor=38bdf8" alt="Network Analysis" />
  <img src="https://img.shields.io/badge/Веб--безопасность_(XSS_/_CSRF_/_CSP)-0f172a?style=for-the-badge&logo=owasp&logoColor=38bdf8" alt="Web Security" />
  <img src="https://img.shields.io/badge/Безопасная_работа_с_памятью_(C%2B%2B)-0f172a?style=for-the-badge&logo=cplusplus&logoColor=38bdf8" alt="Memory Safety" />
  <img src="https://img.shields.io/badge/OSINT_&_Анализ_данных-0f172a?style=for-the-badge&logo=searxng&logoColor=38bdf8" alt="OSINT" />
  <img src="https://img.shields.io/badge/Автоматизация_в_Bash_&_CLI-0f172a?style=for-the-badge&logo=gnubash&logoColor=38bdf8" alt="Bash" />
</div>

---

## ⚙️ Профессиональные и технические навыки

| Направление | Ключевые технологии и практический опыт |
| :--- | :--- |
| **🐧 Linux и работа с терминалом** | Понимание CLI, `Bash/Zsh`, архитектуры POSIX, управление правами (`chmod`, `chown`, `ACL`), мониторинг процессов, службы `systemd`, настройка безопасности ОС (`Debian`, `Kali Linux`). |
| **🌐 Компьютерные сети и протоколы** | Модели OSI и TCP/IP, адресация и маршрутизация, DNS, HTTP/HTTPS, TLS/SSL; захват и разбор трафика (`Wireshark`, `tcpdump`), диагностика узлов, настройка файрволов (`iptables`, `ufw`). |
| **💻 Программирование на C / C++** | Практический опыт на `C` и `C++20` (ООП, RAII, STL, указатели, управление памятью, многопоточность `std::jthread`/`std::stop_token`, `CMake`, `Qt`, `Dear ImGui`, `OpenGL 3` / `DirectX 11`). Работа с системными API **POSIX / Win32** (ФС, CSPRNG, `explicit_bzero`/`SecureZeroMemory`), отладка в `GDB` и `Valgrind`, защита от утечек и переполнения буфера. |
| **🛡️ Front-End и веб-безопасность** | Знание `HTML5`, `CSS3`, DOM и `JavaScript`; понимание основных клиентских угроз OWASP (`XSS`, `CSRF`, `Clickjacking`), настройка защитных HTTP-заголовков (`CSP`, `CORS`, `HSTS`) и безопасная вёрстка. |
| **🐍 Python (Скрипты и автоматизация)** | Базовый синтаксис, скрипты для автоматизации рутинных задач, парсинг текстовых файлов и логов, отправка HTTP-запросов, утилиты проверки конфигураций. |
| **🔧 Инструментарий аудита и разработки** | Работа с `Git / GitHub`, аудит портов и сервисов (`Nmap`), сборка проектов (`CMake`, `Make`, `MinGW`), изучение стандартов ИБ и принципов защищённой разработки. |

### 🧰 Инструменты и ОС

<p>
  <img src="https://img.shields.io/badge/Debian-A81D33?style=flat-square&logo=debian&logoColor=white" alt="Debian" />
  <img src="https://img.shields.io/badge/Kali_Linux-557C94?style=flat-square&logo=kalilinux&logoColor=white" alt="Kali Linux" />
  <img src="https://img.shields.io/badge/Wireshark-1679A7?style=flat-square&logo=wireshark&logoColor=white" alt="Wireshark" />
  <img src="https://img.shields.io/badge/Nmap-0f172a?style=flat-square&logo=nmap&logoColor=38bdf8" alt="Nmap" />
  <img src="https://img.shields.io/badge/Bash%20%2F%20Zsh-4EAA25?style=flat-square&logo=gnubash&logoColor=white" alt="Bash/Zsh" />
  <img src="https://img.shields.io/badge/GDB%20%2F%20Valgrind-1e293b?style=flat-square&logo=gnu&logoColor=white" alt="GDB/Valgrind" />
  <img src="https://img.shields.io/badge/Iptables%20%2F%20UFW-1e293b?style=flat-square&logo=linux&logoColor=38bdf8" alt="Iptables/UFW" />
  <img src="https://img.shields.io/badge/Git%20%2F%20GitHub-181717?style=flat-square&logo=github&logoColor=white" alt="Git/GitHub" />
  <img src="https://img.shields.io/badge/VS%20Code-007ACC?style=flat-square&logo=visualstudiocode&logoColor=white" alt="VS Code" />
  <img src="https://img.shields.io/badge/Qt-41CD52?style=flat-square&logo=qt&logoColor=white" alt="Qt" />
  <img src="https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white" alt="CMake" />
</p>

---

## 🌍 Языки и интересы

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>🗣️ Иностранные языки</h4>
      <ul>
        <li><b>Русский</b> — Родной</li>
        <li><b>Английский</b> — B1 (Средний): чтение технической документации, бюллетеней ИБ и стандартов OWASP</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>🎯 Интересы и устремления</h4>
      <ul>
        <li><b>CTF и состязания:</b> практические задачи по анализу уязвимостей и механизмам защиты</li>
        <li><b>Homelab и виртуализация:</b> изолированные тестовые среды, файрволы и харденинг ОС</li>
        <li><b>Исследования в ИБ:</b> бюллетени безопасности, стандарты OWASP, профильная литература</li>
        <li><b>Спорт:</b> волейбол, регулярные тренировки и дисциплина</li>
      </ul>
    </td>
  </tr>
</table>

---

## 📊 Статистика GitHub

<div align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=Timka111&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0d1117&title_color=38bdf8&icon_color=38bdf8&text_color=cbd5e1" alt="GitHub Stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Timka111&layout=compact&theme=tokyonight&hide_border=true&bg_color=0d1117&title_color=38bdf8&text_color=cbd5e1" alt="Top Languages" />
</div>

---

<div align="center">
  <sub>🌐 Полная интерактивная веб-версия резюме доступна в этом репозитории (<a href="./index.html"><code>index.html</code></a> / <a href="https://timka111.github.io/Timka111/">GitHub Pages</a>).</sub>
</div>
