# grrrrrrrain
Granular synthesizer

Granular synthesizer. All parameters are live.

Granular Core
Term	English	Description (RU)
Grain Size	Grain Size	Длина окна одной гранулы (мс).
Density	Density / Grain Rate	Гранул в секунду.
Position	Position / Playhead	Точка чтения в буфере (0–100%).
Position Jitter	Position Jitter / Spray	Случайное смещение позиции каждой гранулы.
Pitch	Pitch	Транспозиция в полутонах.
Pitch Jitter	Pitch Jitter / Spread	Случайный разброс высоты на гранулу.
Pan	Pan	Стерео-позиция.
Window Shape	Window Shape / Envelope	Огибающая: Linear / Hann / Triangular.
Overlap	Grain Overlap	Множитель перекрытия гранул.
Direction	Grain Direction	Forward / Reverse / Random.
Spawn Mode	Spawn Mode	Regular / Random / Poisson.
Grain Count	Grain Count	Лимит активных гранул.
Freeze	Freeze	Заморозка позиции.
Buffer Loop	Buffer Loop	Зацикливание буфера.
Playback & Transport
Term	English	Description (RU)
Time Stretch	Time Stretch	Масштабирование времени гранул.
Playback Rate	Playback Rate	Скорость чтения (влияет на питч).
Auto-Scan	Auto-Scan	Автоматическое движение позиции.
Scan Speed	Scan Speed	Секунд на проход.
Scrubbing	Scrubbing	Перетаскивание позиции по волновой форме.
Effects
Term	English	Description (RU)
Filter Type	Filter Type	Lowpass / Highpass / Bandpass.
Cutoff	Filter Cutoff	Частота среза.
Resonance	Resonance / Q	Добротность фильтра.
Reverb Mix	Reverb Mix	Доля влажного сигнала.
Reverb Size	Reverb Size / Decay	Длина импульса.
Pre-delay	Pre-delay	Задержка перед ревербом.
Delay Mix	Delay Mix	Доля задержки.
Delay Time	Delay Time	Время задержки.
Delay Feedback	Delay Feedback	Обратная связь.
Chorus	Chorus	Модуляция задержки.
Distortion	Distortion / Drive	Искажение.
EQ	EQ	3-полосный эквалайзер.
Compressor	Compressor	Динамическая обработка.
Limiter	Limiter	Ограничитель пиков.
Stereo Width	Stereo Width	Ширина стерео.
Modulation
Term	English	Description (RU)
LFO	LFO	Низкочастотный осциллятор.
LFO Target	LFO Target	Position / Pitch / Pan / Density / Grain Size / Cutoff.
LFO Waveform	LFO Waveform	Sine / Triangle / Saw / Square.
LFO Rate	LFO Rate	Частота LFO.
LFO Depth	LFO Depth	Глубина модуляции.
Random Modulation	Random Modulation	Случайная модуляция.
Envelope	Envelope (Master)	ADSR на мастер-гейн.
Output & Recording
Term	English	Description (RU)
Master Gain	Master Gain	Общая громкость.
Output Mode	Output Mode	Stereo / Mono.
Sample Rate	Sample Rate	Частота WAV-экспорта.
Bit Depth	Bit Depth	16-bit / 24-bit PCM.
Duration	Duration	Длительность рендера.
Export WAV	Export WAV	Офлайн-рендер в WAV.
MIDI Learn	MIDI Learn	Привязка MIDI CC (Chrome/Edge).
Presets & Session
Term	English	Description (RU)
Save Preset	Save Preset	Сохранение в localStorage.
Export JSON	Export JSON	Выгрузка пресета.
Import JSON	Import JSON	Загрузка пресета.
Randomize	Randomize	Случайные настройки.
Store A / B	A/B Compare	Два набора для сравнения.
Reset All	Reset All	Сброс к значениям по умолчанию.
