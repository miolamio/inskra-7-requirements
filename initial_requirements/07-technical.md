# Iskra-7: Техническая реализация

## Стек технологий

| Компонент | Технология |
|-----------|------------|
| Runtime | WebAssembly (браузер) |
| Язык | TypeScript / Rust (для WASM) |
| UI Framework | Vanilla JS или Preact (минимализм) |
| Звуковая связь | ggwave (WASM-порт) |
| LLM | llama.cpp (WASM-порт) |
| Хранение | localStorage |
| Сборка | Vite или esbuild |

## Архитектура системы

```
┌─────────────────────────────────────────────────────────────┐
│                        БРАУЗЕР                              │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐          │
│  │     UI      │  │   Audio     │  │  Storage    │          │
│  │  (Preact)   │  │   Manager   │  │  (localStorage)        │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘          │
│         │                │                │                 │
│         └────────────────┼────────────────┘                 │
│                          │                                  │
│                    ┌─────┴─────┐                            │
│                    │   Agent   │                            │
│                    │   Core    │                            │
│                    └─────┬─────┘                            │
│                          │                                  │
│         ┌────────────────┼────────────────┐                 │
│         │                │                │                 │
│  ┌──────┴──────┐  ┌──────┴──────┐  ┌──────┴──────┐          │
│  │   State     │  │   ggwave    │  │   LLM       │          │
│  │   Machine   │  │   (WASM)    │  │   (WASM)    │          │
│  └─────────────┘  └─────────────┘  └─────────────┘          │
│                                                             │
├─────────────────────────────────────────────────────────────┤
│                    Web Audio API                            │
├─────────────────────────────────────────────────────────────┤
│              Микрофон ◄────────────► Динамик                │
└─────────────────────────────────────────────────────────────┘
```

## Структура проекта

```
iskra-7/
├── docs/                    # Документация
│   ├── 01-concept.md
│   ├── 02-protocol.md
│   └── ...
├── src/
│   ├── core/
│   │   ├── agent.ts         # Главный класс агента
│   │   ├── personality.ts   # Генерация характера
│   │   ├── state-machine.ts # Конечный автомат
│   │   └── energy.ts        # Управление энергией
│   ├── communication/
│   │   ├── ggwave.ts        # Обёртка над ggwave WASM
│   │   ├── protocol.ts      # TOON парсер/сериализатор
│   │   ├── message.ts       # Типы сообщений
│   │   └── coordinator.ts   # Координация эфира
│   ├── brain/
│   │   ├── llm.ts           # Обёртка над llama.cpp WASM
│   │   ├── prompts.ts       # Шаблоны промптов
│   │   └── interpreter.ts   # Интерпретация откровений
│   ├── ui/
│   │   ├── components/
│   │   │   ├── Avatar.ts    # Процедурный аватар
│   │   │   ├── Status.ts    # Панель статуса
│   │   │   ├── WorldView.ts # Картина мира
│   │   │   ├── Thoughts.ts  # Поток мыслей
│   │   │   └── Controls.ts  # Панель управления
│   │   ├── App.ts           # Главный компонент
│   │   └── styles.css       # Стили
│   ├── storage/
│   │   ├── persistence.ts   # Сохранение/загрузка
│   │   └── schema.ts        # Схема данных
│   ├── utils/
│   │   ├── random.ts        # Нормальное распределение
│   │   ├── hash.ts          # Хеширование для seed
│   │   └── time.ts          # Работа со временем
│   └── main.ts              # Точка входа
├── wasm/
│   ├── ggwave/              # ggwave WASM модуль
│   └── llama/               # llama.cpp WASM модуль
├── public/
│   ├── index.html
│   └── models/              # LLM модели (GGUF)
├── package.json
├── tsconfig.json
└── vite.config.ts
```

## Ключевые модули

### 1. Agent Core

Главный класс, объединяющий все компоненты:

```typescript
class Agent {
  id: number;
  name: string;
  personality: Personality;
  state: AgentState;
  
  private stateMachine: StateMachine;
  private communication: Communication;
  private brain: Brain;
  private ui: UI;
  
  constructor(config?: AgentConfig) {
    // Загрузка из localStorage или создание нового
  }
  
  start(): void {
    // Запуск основного цикла
  }
  
  receiveRevelation(text: string): void {
    // Обработка откровения от Наблюдателя
  }
  
  addEnergy(amount: number): void {
    // Подкормка от Наблюдателя
  }
  
  private tick(): void {
    // Один цикл жизни агента
  }
}
```

### 2. Personality

Генерация и хранение характера:

```typescript
interface Personality {
  temperament: number;  // -1.0 ... +1.0
  cognition: number;    // -1.0 ... +1.0
  social: number;       // -1.0 ... +1.0
  trust: number;        // -1.0 ... +1.0
  hypothesis: string;
}

function generatePersonality(): Personality {
  return {
    temperament: clamp(normalRandom(0, 0.33), -1, 1),
    cognition: clamp(normalRandom(0, 0.33), -1, 1),
    social: clamp(normalRandom(0, 0.33), -1, 1),
    trust: clamp(normalRandom(0, 0.33), -1, 1),
    hypothesis: randomChoice(HYPOTHESES)
  };
}

function generateName(id: number, personality: Personality): string {
  const dominant = getDominantTrait(personality);
  const prefix = randomChoice(PREFIXES[dominant]);
  return `${prefix}-${id}`;
}
```

### 3. State Machine

Конечный автомат для быстрых реакций:

```typescript
enum State {
  IDLE,
  LISTENING,
  SPEAKING,
  THINKING,
  DYING
}

enum Event {
  TICK,
  MESSAGE_RECEIVED,
  SILENCE_TIMEOUT,
  SPEAK_READY,
  ENERGY_LOW,
  REVELATION,
  ENERGY_ZERO
}

class StateMachine {
  private state: State = State.IDLE;
  private timers: Map<string, number> = new Map();
  
  transition(event: Event, data?: any): Action[] {
    // Возвращает список действий для выполнения
  }
  
  private shouldEscalateToLLM(event: Event): boolean {
    // Определяет, нужно ли передать управление LLM
  }
}
```

### 4. Communication (ggwave)

Обёртка над ggwave:

```typescript
class Communication {
  private ggwave: GGWaveModule;
  private instance: number;
  private audioContext: AudioContext;
  private isListening: boolean = false;
  
  async init(): Promise<void> {
    this.ggwave = await ggwave_factory();
    const params = this.ggwave.getDefaultParameters();
    params.sampleRateInp = 48000;
    params.sampleRateOut = 48000;
    this.instance = this.ggwave.init(params);
  }
  
  async send(message: Message): Promise<void> {
    const toon = serializeToTOON(message);
    const waveform = this.ggwave.encode(
      this.instance, 
      toon, 
      this.ggwave.ProtocolId.GGWAVE_PROTOCOL_AUDIBLE_FAST, 
      10
    );
    await this.playWaveform(waveform);
  }
  
  startListening(callback: (msg: Message) => void): void {
    // Запуск захвата аудио
  }
  
  stopListening(): void {
    // Остановка захвата
  }
}
```

### 5. Protocol (TOON)

Сериализация и парсинг сообщений:

```typescript
interface Message {
  id: number;
  t: MessageType;
  to?: number;
  msg?: string;
  e: number;
}

type MessageType = 'ping' | 'pong' | 'say' | 'ask' | 'know' | 'rev' | 'help' | 'bye';

function serializeToTOON(message: Message): string {
  let result = `id:${message.id}\n`;
  result += `t:${message.t}\n`;
  if (message.to !== undefined) {
    result += `to:${message.to}\n`;
  }
  if (message.msg) {
    result += `msg:${message.msg}\n`;
  }
  result += `e:${message.e}`;
  return result;
}

function parseFromTOON(toon: string): Message | null {
  const lines = toon.trim().split('\n');
  const result: Partial<Message> = {};
  
  for (const line of lines) {
    const [key, ...valueParts] = line.split(':');
    const value = valueParts.join(':');
    
    switch (key) {
      case 'id': result.id = parseInt(value); break;
      case 't': result.t = value as MessageType; break;
      case 'to': result.to = parseInt(value); break;
      case 'msg': result.msg = value; break;
      case 'e': result.e = parseInt(value); break;
    }
  }
  
  if (result.id !== undefined && result.t && result.e !== undefined) {
    return result as Message;
  }
  return null;
}
```

### 6. Brain (LLM)

Обёртка над llama.cpp WASM:

```typescript
class Brain {
  private llama: LlamaModule;
  private model: LlamaModel;
  private context: LlamaContext;
  
  async init(modelPath: string): Promise<void> {
    this.llama = await import('./wasm/llama/llama.js');
    this.model = await this.llama.loadModel(modelPath);
    this.context = this.llama.createContext(this.model);
  }
  
  async think(prompt: string): Promise<string> {
    const response = await this.llama.generate(this.context, prompt, {
      maxTokens: 100,
      temperature: 0.7
    });
    return response;
  }
  
  buildPrompt(agent: Agent, task: string): string {
    return PROMPT_TEMPLATE
      .replace('{name}', agent.name)
      .replace('{personality}', describePersonality(agent.personality))
      .replace('{state}', JSON.stringify(agent.state))
      .replace('{task}', task);
  }
}
```

### 7. Storage

Сохранение и загрузка состояния:

```typescript
const STORAGE_KEY = 'iskra7_agent';

interface StoredState {
  id: number;
  name: string;
  personality: Personality;
  energy: number;
  age: number;
  mood: string;
  knownAgents: number[];
  worldFacts: string[];
  revelations: string[];
  lastContact: number;
  messagesSent: number;
  messagesReceived: number;
}

function save(agent: Agent): void {
  const state: StoredState = {
    id: agent.id,
    name: agent.name,
    personality: agent.personality,
    energy: agent.state.energy,
    age: agent.state.age,
    mood: agent.state.mood,
    knownAgents: agent.state.knownAgents,
    worldFacts: agent.state.worldFacts,
    revelations: agent.state.revelations,
    lastContact: agent.state.lastContact,
    messagesSent: agent.state.messagesSent,
    messagesReceived: agent.state.messagesReceived
  };
  localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
}

function load(): StoredState | null {
  const data = localStorage.getItem(STORAGE_KEY);
  if (!data) return null;
  return JSON.parse(data);
}
```

### 8. Avatar Generator

Процедурная генерация аватара:

```typescript
function generateAvatar(
  seed: string, 
  energy: number,
  size: number = 100
): SVGElement {
  const hash = hashString(seed);
  
  const symmetry = hash[0] % 3; // 0: 4-лучевая, 1: 6-лучевая, 2: зеркальная
  const shapeType = hash[1] % 4; // 0: круги, 1: треугольники, 2: линии, 3: дуги
  const complexity = hash[2] % 3; // 0: простой, 1: средний, 2: детальный
  
  const hue = hash[3] % 360;
  const saturation = mapEnergy(energy, 20, 80); // Энергия влияет на насыщенность
  const lightness = mapEnergy(energy, 30, 60);
  
  const svg = createSVG(size, size);
  const color = `hsl(${hue}, ${saturation}%, ${lightness}%)`;
  
  // Генерация фигур на основе параметров
  const shapes = generateShapes(shapeType, complexity, size / 2);
  
  // Применение симметрии
  const symmetricShapes = applySymmetry(shapes, symmetry);
  
  // Отрисовка
  for (const shape of symmetricShapes) {
    svg.appendChild(renderShape(shape, color));
  }
  
  return svg;
}
```

## Основной цикл

```typescript
class Agent {
  private tickInterval: number = 1000; // 1 секунда
  private running: boolean = false;
  
  start(): void {
    this.running = true;
    this.communication.startListening(this.onMessageReceived.bind(this));
    this.loop();
  }
  
  private async loop(): Promise<void> {
    while (this.running) {
      await this.tick();
      await sleep(this.tickInterval);
    }
  }
  
  private async tick(): Promise<void> {
    // 1. Обновить возраст
    this.state.age += 1;
    
    // 2. Потратить базовую энергию
    this.state.energy -= ENERGY_COST.IDLE;
    
    // 3. Проверить смерть
    if (this.state.energy <= 0) {
      await this.die();
      return;
    }
    
    // 4. Получить действия от автомата
    const actions = this.stateMachine.transition(Event.TICK);
    
    // 5. Выполнить действия
    for (const action of actions) {
      await this.executeAction(action);
    }
    
    // 6. Обновить UI
    this.ui.update(this.state);
    
    // 7. Сохранить состояние
    save(this);
  }
}
```

## Зависимости и размеры

| Модуль | Примерный размер |
|--------|------------------|
| ggwave WASM | ~100 KB |
| llama.cpp WASM | ~500 KB |
| LLM модель (smolLM) | ~270 MB |
| LLM модель (Qwen2.5-0.5B) | ~500 MB |
| UI + логика | ~50 KB |

**Итого:** ~300 MB - 600 MB в зависимости от модели.

Модель загружается один раз и кешируется браузером.

## Производительность

| Операция | Примерное время |
|----------|-----------------|
| Парсинг TOON | <1 мс |
| Кодирование ggwave | ~50 мс |
| Декодирование ggwave | ~10 мс |
| LLM инференс (короткий) | 500-2000 мс |
| LLM инференс (длинный) | 2000-5000 мс |
| Сохранение в localStorage | <5 мс |

## Совместимость браузеров

| Браузер | Поддержка |
|---------|-----------|
| Chrome 90+ | ✅ Полная |
| Firefox 90+ | ✅ Полная |
| Safari 15+ | ⚠️ Требует тестирования WASM |
| Edge 90+ | ✅ Полная |
| Mobile Chrome | ⚠️ Ограничения по памяти для LLM |
| Mobile Safari | ⚠️ Ограничения по памяти для LLM |

## Требования к устройству

| Параметр | Минимум | Рекомендуется |
|----------|---------|---------------|
| RAM | 2 GB свободно | 4 GB свободно |
| CPU | 2 ядра | 4 ядра |
| Браузер | Современный с WASM | Chrome/Firefox последней версии |
| Микрофон | Обязательно | — |
| Динамик | Обязательно | — |
