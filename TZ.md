Техническое задание: Music Energy Analyzer

1. Цель проекта
Сервис помогает создателям плейлистов анализировать музыкальные треки по жанрам, энергетике (0–100), темпу (BPM). Позволяет подбирать треки для баланса настроения плейлиста.

2. Роли пользователей
    - Гость – поиск трека, просмотр его характеристик, общая статистика.
    - Зарегистрированный пользователь – сохранять треки в избранное, создавать плейлисты, получать рекомендации.
    - Администратор – управление треками, пользователями, просмотр логов.

3. Модели данных
    Track
    	- title (CharField), artist (CharField), spotify_id (CharField, unique)
	- genre (CharField), energy (FloatField), tempo (FloatField), valence (FloatField)
	- created_at (DateTimeField)

UserProfile (расширение User)
    - user (OneToOneField), favorite_tracks (ManyToManyField к Track)

Playlist
    - name (CharField), owner (ForeignKey к User), tracks (ManyToManyField к Track)
    - created_at (DateTimeField)
    - avg_energy (свойство, агрегация)

4. Ключевой функционал
    - Пользователь вводит название трека и исполнителя → система через Spotify API получает energy, tempo, genre → создаёт запись в БД.
    - Пользователь видит карточку трека с числовыми метриками и графиком energy/tempo.
    - Авторизованный пользователь создаёт плейлист, добавляет треки, видит среднюю энергию.
    - Система предлагает треки для повышения/понижения общей энергии плейлиста.
    - Гость смотрит общую статистику: гистограмма жанров, scatter plot энергия vs темп.

5. Внешние интеграции / аналитика
    - Spotify Web API (audio_features, поиск треков)
    - Plotly + Pandas для интерактивных графиков