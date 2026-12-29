# PixelDungeon

// ============================================================================
// Pixel Blade-style Dungeon Controls (Auto-Switching KBM / Gamepad / Touch)
// Paste directly into a ```ts block in README.md or split into src/ files.
// ============================================================================

export type InputMode = 'keyboard' | 'gamepad' | 'touch';
export type GameAction = 'attack' | 'dash' | 'block' | 'parry' | 'interact';

export interface Vector2 {
  x: number;
  y: number;
}

export interface InputSnapshot {
  mode: InputMode;
  move: Vector2;
  aim: Vector2;
  actions: Record<GameAction, boolean>;
  justPressed: Record<GameAction, boolean>;
}

export type PromptMap = Record<GameAction, string>;

export const PROMPT_LABELS: Record<InputMode, PromptMap> = {
  keyboard: {
    attack: 'LMB / J',
    dash: 'Space / Shift',
    block: 'RMB / K',
    parry: 'Q / F',
    interact: 'E',
  },
  gamepad: {
    attack: 'X / Square',
    dash: 'A / Cross',
    block: 'LB / L1',
    parry: 'RB / R1',
    interact: 'Y / Triangle',
  },
  touch: {
    attack: 'ATK',
    dash: 'DASH',
    block: 'BLK',
    parry: 'PRY',
    interact: 'USE',
  },
};

export interface PlayerStats {
  hp: number;
  maxHp: number;
  stamina: number;
  maxStamina: number;
  staminaRegenPerSec: number;
}

export type CombatState =
  | 'idle'
  | 'attacking'
  | 'dashing'
  | 'blocking'
  | 'parrying'
  | 'staggered';

export interface CombatConfig {
  comboWindowMs: number;
  attackBufferMs: number;
  dashDurationMs: number;
  invulnDurationMs: number;
  dashCooldownMs: number;
  dashStaminaCost: number;
  blockDamageReduction: number;
  blockStaminaDrainPerSec: number;
  parryWindowMs: number;
  parryStaminaRefund: number;
  hitstopMs: number;
}

export const DEFAULT_COMBAT_CONFIG: CombatConfig = {
  comboWindowMs: 520,
  attackBufferMs: 140,
  dashDurationMs: 220,
  invulnDurationMs: 180,
  dashCooldownMs: 550,
  dashStaminaCost: 25,
  blockDamageReduction: 0.7,
  blockStaminaDrainPerSec: 18,
  parryWindowMs: 160,
  parryStaminaRefund: 20,
  hitstopMs: 45,
};

type ModeListener = (mode: InputMode, prompts: PromptMap) => void;

function createActionRecord(value: boolean): Record<GameAction, boolean> {
  return {
    attack: value,
    dash: value,
    block: value,
    parry: value,
    interact: value,
  };
}

export class InputManager {
  private mode: InputMode = 'keyboard';
  private listeners = new Set<ModeListener>();

  private keysDown = new Set<string>();
  private pointerPos: Vector2 = { x: 0, y: 0 };
  private touchMove: Vector2 = { x: 0, y: 0 };
  private touchActions = createActionRecord(false);

  private prevHeld = createActionRecord(false);
  private currentHeld = createActionRecord(false);
  private justPressed = createActionRecord(false);

  private touchOverlayEl: HTMLElement | null = null;
  private promptEls = new Map<GameAction, HTMLElement>();

  constructor(touchOverlaySelector = '[data-touch-controls]') {
    if (typeof document !== 'undefined') {
      this.touchOverlayEl = document.querySelector(touchOverlaySelector);
      this.bindDomEvents();
      this.syncTouchVisibility();
    }
  }

  onModeChange(listener: ModeListener): () => void {
    this.listeners.add(listener);
    listener(this.mode, PROMPT_LABELS[this.mode]);
    return () => this.listeners.delete(listener);
  }

  registerPromptElement(action: GameAction, el: HTMLElement): void {
    this.promptEls.set(action, el);
    el.textContent = PROMPT_LABELS[this.mode][action];
  }

  setTouchJoystick(vec: Vector2): void {
    this.touchMove = { x: vec.x, y: vec.y };
    if (Math.hypot(vec.x, vec.y) > 0.15) {
      this.switchMode('touch');
    }
  }

  setTouchAction(action: GameAction, pressed: boolean): void {
    this.touchActions[action] = pressed;
    if (pressed) {
      this.switchMode('touch');
    }
  }

  poll(): InputSnapshot {
    const gamepad = this.readGamepad();
    const move = this.computeMove(gamepad);
    const aim = this.computeAim(gamepad, move);

    const nextHeld = createActionRecord(false);
    const actions: GameAction[] = ['attack', 'dash', 'block', 'parry', 'interact'];

    for (const action of actions) {
      const kbmActive = this.isKeyboardActionHeld(action);
      const padActive = gamepad ? this.isGamepadActionHeld(gamepad, action) : false;
      const touchActive = this.touchActions[action];

      nextHeld[action] = kbmActive || padActive || touchActive;
      this.justPressed[action] = nextHeld[action] && !this.prevHeld[action];
    }

    this.prevHeld = nextHeld;
    this.currentHeld = { ...nextHeld };

    return {
      mode: this.mode,
      move,
      aim,
      actions: this.currentHeld,
      justPressed: { ...this.justPressed },
    };
  }

  private switchMode(next: InputMode): void {
    if (this.mode === next) return;
    this.mode = next;
    this.syncTouchVisibility();
    this.syncPromptLabels();
    const prompts = PROMPT_LABELS[this.mode];
    for (const listener of this.listeners) {
      listener(this.mode, prompts);
    }
  }

  private syncTouchVisibility(): void {
    if (!this.touchOverlayEl) return;
    const showTouch = this.mode === 'touch';
    this.touchOverlayEl.style.display = showTouch ? 'flex' : 'none';
    this.touchOverlayEl.setAttribute('aria-hidden', String(!showTouch));
  }

  private syncPromptLabels(): void {
    const prompts = PROMPT_LABELS[this.mode];
    for (const [action, el] of this.promptEls.entries()) {
      el.textContent = prompts[action];
    }
  }

  private bindDomEvents(): void {
    window.addEventListener('keydown', (e) => {
      this.keysDown.add(e.code);
      this.switchMode('keyboard');
    });

    window.addEventListener('keyup', (e) => {
      this.keysDown.delete(e.code);
    });

    window.addEventListener('pointermove', (e) => {
      if (e.pointerType === 'touch') {
        this.switchMode('touch');
      } else {
        this.pointerPos = { x: e.clientX, y: e.clientY };
        this.switchMode('keyboard');
      }
    });

    window.addEventListener('pointerdown', (e) => {
      if (e.pointerType === 'touch') {
        this.switchMode('touch');
      } else {
        this.keysDown.add(`Mouse${e.button}`);
        this.switchMode('keyboard');
      }
    });

    window.addEventListener('pointerup', (e) => {
      this.keysDown.delete(`Mouse${e.button}`);
    });
  }

  private readGamepad(): Gamepad | null {
    if (typeof navigator === 'undefined' || !navigator.getGamepads) return null;
    const pads = navigator.getGamepads();
    for (const pad of pads) {
      if (!pad || !pad.connected) continue;
      const stickMoved = pad.axes.some((v) => Math.abs(v) > 0.25);
      const buttonPressed = pad.buttons.some((b) => b.pressed);
      if (stickMoved || buttonPressed) {
        this.switchMode('gamepad');
        return pad;
      }
    }
    return pads.find((p): p is Gamepad => Boolean(p && p.connected)) ?? null;
  }

  private computeMove(pad: Gamepad | null): Vector2 {
    if (this.mode === 'touch') {
      return this.normalize(this.touchMove);
    }

    let x = 0;
    let y = 0;
    if (this.keysDown.has('KeyA') || this.keysDown.has('ArrowLeft')) x -= 1;
    if (this.keysDown.has('KeyD') || this.keysDown.has('ArrowRight')) x += 1;
    if (this.keysDown.has('KeyW') || this.keysDown.has('ArrowUp')) y -= 1;
    if (this.keysDown.has('KeyS') || this.keysDown.has('ArrowDown')) y += 1;

    if (x !== 0 || y !== 0) {
      return this.normalize({ x, y });
    }

    if (pad) {
      const gx = Math.abs(pad.axes[0] ?? 0) > 0.2 ? pad.axes[0] : 0;
      const gy = Math.abs(pad.axes[1] ?? 0) > 0.2 ? pad.axes[1] : 0;
      return this.normalize({ x: gx, y: gy });
    }

    return { x: 0, y: 0 };
  }

  private computeAim(pad: Gamepad | null, move: Vector2): Vector2 {
    if (this.mode === 'gamepad' && pad) {
      const rx = pad.axes[2] ?? 0;
      const ry = pad.axes[3] ?? 0;
      if (Math.hypot(rx, ry) > 0.25) {
        return this.normalize({ x: rx, y: ry });
      }
    }
    if (this.mode === 'keyboard') {
      return { ...this.pointerPos };
    }
    return Math.hypot(move.x, move.y) > 0 ? { ...move } : { x: 1, y: 0 };
  }

  private isKeyboardActionHeld(action: GameAction): boolean {
    switch (action) {
      case 'attack':
        return this.keysDown.has('Mouse0') || this.keysDown.has('KeyJ');
      case 'dash':
        return this.keysDown.has('Space') || this.keysDown.has('ShiftLeft');
      case 'block':
        return this.keysDown.has('Mouse2') || this.keysDown.has('KeyK');
      case 'parry':
        return this.keysDown.has('KeyQ') || this.keysDown.has('KeyF');
      case 'interact':
        return this.keysDown.has('KeyE');
    }
  }

  private isGamepadActionHeld(pad: Gamepad, action: GameAction): boolean {
    switch (action) {
      case 'attack':
        return Boolean(pad.buttons[2]?.pressed || pad.buttons[7]?.pressed);
      case 'dash':
        return Boolean(pad.buttons[0]?.pressed || pad.buttons[5]?.pressed);
      case 'block':
        return Boolean(pad.buttons[4]?.pressed || pad.buttons[6]?.pressed);
      case 'parry':
        return Boolean(pad.buttons[5]?.pressed);
      case 'interact':
        return Boolean(pad.buttons[3]?.pressed);
    }
  }

  private normalize(v: Vector2): Vector2 {
    const len = Math.hypot(v.x, v.y);
    if (len <= 1) return { x: v.x, y: v.y };
    return { x: v.x / len, y: v.y / len };
  }
}

export class CombatController {
  private state: CombatState = 'idle';
  private comboStep = 0;
  private comboResetAtMs = 0;
  private attackBufferedUntilMs = 0;

  private stateEndsAtMs = 0;
  private invulnUntilMs = 0;
  private dashCooldownUntilMs = 0;
  private parryWindowEndsAtMs = 0;
  private hitstopUntilMs = 0;

  constructor(
    private stats: PlayerStats,
    private config: CombatConfig = DEFAULT_COMBAT_CONFIG,
  ) {}

  getState(): CombatState {
    return this.state;
  }

  getComboStep(): number {
    return this.comboStep;
  }

  update(input: InputSnapshot, nowMs: number, dtSec: number): void {
    if (nowMs < this.hitstopUntilMs) return;

    if (this.state !== 'blocking' && this.state !== 'parrying') {
      this.stats.stamina = Math.min(
        this.stats.maxStamina,
        this.stats.stamina + this.stats.staminaRegenPerSec * dtSec,
      );
    }

    if (this.comboStep > 0 && nowMs > this.comboResetAtMs) {
      this.comboStep = 0;
    }

    if (input.justPressed.attack) {
      this.attackBufferedUntilMs = nowMs + this.config.attackBufferMs;
    }

    if (input.justPressed.dash && this.canDash(nowMs)) {
      this.startDash(nowMs);
      return;
    }

    if (input.justPressed.parry) {
      this.startParry(nowMs);
      return;
    }

    if (this.state !== 'idle' && this.state !== 'blocking' && nowMs >= this.stateEndsAtMs) {
      this.state = 'idle';
    }

    if (input.actions.block && this.stats.stamina > 0 && this.state === 'idle') {
      this.state = 'blocking';
      this.stats.stamina = Math.max(
        0,
        this.stats.stamina - this.config.blockStaminaDrainPerSec * dtSec,
      );
    } else if (this.state === 'blocking' && !input.actions.block) {
      this.state = 'idle';
    }

    if (this.state === 'idle' && nowMs <= this.attackBufferedUntilMs) {
      this.startComboAttack(nowMs);
    }
  }

  applyIncomingDamage(rawDamage: number, nowMs: number): {
    damageTaken: number;
    parried: boolean;
    blocked: boolean;
  } {
    if (nowMs < this.invulnUntilMs) {
      return { damageTaken: 0, parried: false, blocked: false };
    }

    const inParryWindow =
      this.state === 'parrying' || nowMs <= this.parryWindowEndsAtMs;

    if (inParryWindow) {
      this.stats.stamina = Math.min(
        this.stats.maxStamina,
        this.stats.stamina + this.config.parryStaminaRefund,
      );
      this.hitstopUntilMs = nowMs + this.config.hitstopMs;
      this.state = 'idle';
      return { damageTaken: 0, parried: true, blocked: false };
    }

    if (this.state === 'blocking') {
      const reduced = Math.max(0, rawDamage * (1 - this.config.blockDamageReduction));
      this.stats.hp = Math.max(0, this.stats.hp - reduced);
      return { damageTaken: reduced, parried: false, blocked: true };
    }

    this.stats.hp = Math.max(0, this.stats.hp - rawDamage);
    return { damageTaken: rawDamage, parried: false, blocked: false };
  }

  private canDash(nowMs: number): boolean {
    return (
      nowMs >= this.dashCooldownUntilMs &&
      this.stats.stamina >= this.config.dashStaminaCost &&
      this.state !== 'staggered'
    );
  }

  private startDash(nowMs: number): void {
    this.stats.stamina -= this.config.dashStaminaCost;
    this.state = 'dashing';
    this.stateEndsAtMs = nowMs + this.config.dashDurationMs;
    this.invulnUntilMs = nowMs + this.config.invulnDurationMs;
    this.dashCooldownUntilMs = nowMs + this.config.dashCooldownMs;
  }

  private startParry(nowMs: number): void {
    this.state = 'parrying';
    this.parryWindowEndsAtMs = nowMs + this.config.parryWindowMs;
    this.stateEndsAtMs = nowMs + this.config.parryWindowMs;
  }

  private startComboAttack(nowMs: number): void {
    this.attackBufferedUntilMs = 0;
    this.comboStep = (this.comboStep % 3) + 1;
    this.comboResetAtMs = nowMs + this.config.comboWindowMs;
    this.state = 'attacking';
    this.stateEndsAtMs = nowMs + 260;
    this.hitstopUntilMs = nowMs + this.config.hitstopMs;
  }
}



/* =========================================================
   PIXEL DUNGEON — RINGS & FISHING SYSTEM
   No models, maps, animations or character controllers.
   ========================================================= */

export type Rarity =
  | 'common'
  | 'uncommon'
  | 'rare'
  | 'epic'
  | 'legendary'
  | 'mythic';

export const RARITIES: Rarity[] = [
  'common',
  'uncommon',
  'rare',
  'epic',
  'legendary',
  'mythic',
];

export interface RingStats {
  damage: number;
  defense: number;
  health: number;
  stamina: number;
  luck: number;
  speed: number;
  criticalChance: number;
  fishingLuck: number;
}

export interface Ring {
  id: string;
  name: string;
  rarity: Rarity;
  tier: number;
  stats: RingStats;
  sellPrice: number;
}

const RING_NAMES: Record<Rarity, string[]> = {
  common: [
    'Copper Ring',
    'Iron Ring',
    'Stone Ring',
    'Woodland Ring',
    'Power Ring',
    'Guard Ring',
    'Swift Ring',
    'Vital Ring',
    'River Ring',
    'Traveler Ring',
  ],
  uncommon: [
    'Silver Ring',
    'Emerald Ring',
    'Hunter Ring',
    'Oak Ring',
    'Spirit Ring',
    'Wind Ring',
    'Fortune Ring',
    'Guardian Ring',
    'Ocean Ring',
    'Moonstone Ring',
  ],
  rare: [
    'Sapphire Ring',
    'Ruby Ring',
    'Frost Ring',
    'Thunder Ring',
    'Shiny Power Ring',
    'Ghost Ring',
    'Crystal Ring',
    'Tidal Ring',
    'Phantom Ring',
    'Dragon Scale Ring',
  ],
  epic: [
    'Shadow Ring',
    'Inferno Ring',
    'Storm Ring',
    'Titan Ring',
    'Amethyst Ring',
    'Bloodstone Ring',
    'Abyss Ring',
    'Celestial Ring',
    'Leviathan Ring',
    'Eclipse Ring',
  ],
  legendary: [
    'Golden King Ring',
    'Phoenix Ring',
    'Dragonheart Ring',
    'Eternal Ring',
    'Sunfire Ring',
    'Ancient Ring',
    'Soul Ring',
    'Thunderlord Ring',
    'Poseidon Ring',
    'Infinity Ring',
  ],
  mythic: [
    'Void Emperor Ring',
    'Ring of Creation',
    'Cosmic Ring',
    'Ring of Eternity',
    'Galaxy Ring',
    'Divine Ring',
    'Ring of Chaos',
    'Reality Ring',
    'Abyssal Ocean Ring',
    'Ring of the Forgotten God',
  ],
};

function emptyStats(): RingStats {
  return {
    damage: 0,
    defense: 0,
    health: 0,
    stamina: 0,
    luck: 0,
    speed: 0,
    criticalChance: 0,
    fishingLuck: 0,
  };
}

const STAT_TYPES: (keyof RingStats)[] = [
  'damage',
  'defense',
  'health',
  'stamina',
  'luck',
  'speed',
  'criticalChance',
  'defense',
  'fishingLuck',
  'damage',
];

export const RINGS: Ring[] = RARITIES.flatMap(
  (rarity, rarityIndex) =>
    RING_NAMES[rarity].map((name, index) => {
      const power = Math.round(
        5 * Math.pow(1.75, rarityIndex)
      );

      const stats = emptyStats();
      const primary = STAT_TYPES[index];

      stats[primary] =
        primary === 'health' ? power * 5 :
        primary === 'criticalChance' ? power * 0.3 :
        primary === 'speed' ? power * 0.4 :
        power;

      if (rarityIndex >= 3) {
        stats.stamina += Math.round(power / 2);
      }

      return {
        id: `ring_${rarity}_${index + 1}`,
        name,
        rarity,
        tier: 1,
        stats,
        sellPrice: power * 15,
      };
    })
);

// ================= RING UPGRADES =================

export function upgradeRing(ring: Ring): Ring {
  if (ring.tier >= 5) return ring;

  const base = RINGS.find(r => r.id === ring.id);

  if (!base) {
    throw new Error('Unknown ring');
  }

  const tier = ring.tier + 1;
  const multiplier = 1 + (tier - 1) * 0.25;
  const stats = emptyStats();

  for (const key of Object.keys(stats) as
    (keyof RingStats)[]) {
    stats[key] = Math.round(
      base.stats[key] * multiplier * 100
    ) / 100;
  }

  return {
    ...base,
    tier,
    stats,
    sellPrice: Math.round(
      base.sellPrice * multiplier
    ),
  };
}

// ================= RING EQUIPMENT =================

export class RingEquipment {
  private slots: [Ring | null, Ring | null] = [
    null,
    null,
  ];

  equip(ring: Ring, slot: 0 | 1): void {
    this.slots[slot] = ring;
  }

  unequip(slot: 0 | 1): Ring | null {
    const ring = this.slots[slot];
    this.slots[slot] = null;
    return ring;
  }

  getEquipped() {
    return [...this.slots];
  }

  getTotalStats(): RingStats {
    const total = emptyStats();

    for (const ring of this.slots) {
      if (!ring) continue;

      for (const key of Object.keys(total) as
        (keyof RingStats)[]) {
        total[key] += ring.stats[key];
      }
    }

    total.criticalChance = Math.min(
      100,
      total.criticalChance
    );

    return total;
  }
}

// ================= FISHING RODS =================

export interface FishingRod {
  id: string;
  name: string;
  rarity: Rarity;
  luck: number;
  speed: number;
  requiredLevel: number;
  price: number;
}

export const FISHING_RODS: FishingRod[] = [
  {
    id: 'wood',
    name: 'Wooden Rod',
    rarity: 'common',
    luck: 0,
    speed: 1,
    requiredLevel: 1,
    price: 0,
  },
  {
    id: 'iron',
    name: 'Iron Rod',
    rarity: 'uncommon',
    luck: 10,
    speed: 1.2,
    requiredLevel: 5,
    price: 500,
  },
  {
    id: 'crystal',
    name: 'Crystal Rod',
    rarity: 'rare',
    luck: 25,
    speed: 1.5,
    requiredLevel: 10,
    price: 2500,
  },
  {
    id: 'phantom',
    name: 'Phantom Rod',
    rarity: 'epic',
    luck: 45,
    speed: 1.8,
    requiredLevel: 20,
    price: 10000,
  },
  {
    id: 'golden',
    name: 'Golden Rod',
    rarity: 'legendary',
    luck: 75,
    speed: 2.2,
    requiredLevel: 35,
    price: 50000,
  },
  {
    id: 'cosmic',
    name: 'Cosmic Rod',
    rarity: 'mythic',
    luck: 120,
    speed: 3,
    requiredLevel: 50,
    price: 250000,
  },
];

// ================= FISH CATALOG =================

export interface Fish {
  id: string;
  name: string;
  rarity: Rarity;
  price: number;
  xp: number;
}

const FISH_NAMES: string[][] = [
  [
    'Minnow',
    'Bluegill',
    'Carp',
    'Perch',
  ],
  [
    'Bass',
    'Trout',
    'Catfish',
    'Silver Salmon',
  ],
  [
    'Crystal Koi',
    'Icefin',
    'Golden Trout',
    'Thunder Eel',
  ],
  [
    'Ghost Fish',
    'Lavafin',
    'Shadow Shark',
    'Phantom Koi',
  ],
  [
    'Golden Leviathan',
    'Phoenix Fish',
    'Dragonfish',
    'Celestial Ray',
  ],
  [
    'Void Leviathan',
    'Cosmic Koi',
    'Galaxy Shark',
    'Ancient Abyssal Serpent',
  ],
];

const FISH_PRICES = [
  10, 40, 150, 600, 2500, 15000,
];

const FISH_XP = [
  5, 15, 40, 100, 250, 1000,
];

export const FISH: Fish[] = RARITIES.flatMap(
  (rarity, index) =>
    FISH_NAMES[index].map((name, i) => ({
      id: `fish_${index}_${i}`,
      name,
      rarity,
      price: FISH_PRICES[index],
      xp: FISH_XP[index],
    }))
);

// ================= FISHING TREASURE =================

export const FISHING_TREASURES = [
  {
    id: 'lost_coin_pouch',
    name: 'Lost Coin Pouch',
    rarity: 'uncommon',
    value: 100,
  },
  {
    id: 'sunken_chest',
    name: 'Sunken Chest',
    rarity: 'rare',
    value: 500,
  },
  {
    id: 'ancient_pearl',
    name: 'Ancient Pearl',
    rarity: 'epic',
    value: 2000,
  },
  {
    id: 'golden_relic',
    name: 'Golden Relic',
    rarity: 'legendary',
    value: 10000,
  },
  {
    id: 'cosmic_pearl',
    name: 'Cosmic Pearl',
    rarity: 'mythic',
    value: 50000,
  },
] as const;

// ================= RARITY CALCULATION =================

export function rollRarity(luck = 0): Rarity {
  const weights = [
    55, 27, 12, 4.5, 1.3, 0.2,
  ];

  const safeLuck = Math.max(
    0,
    Math.min(200, luck)
  );

  const adjusted = weights.map(
    (weight, index) =>
      weight * (1 + safeLuck * index / 200)
  );

  const total = adjusted.reduce(
    (sum, weight) => sum + weight,
    0
  );

  let roll = Math.random() * total;

  for (let i = 0; i < adjusted.length; i++) {
    roll -= adjusted[i];

    if (roll <= 0) return RARITIES[i];
  }

  return 'common';
}

function randomItem<T>(items: T[]): T {
  return items[
    Math.floor(Math.random() * items.length)
  ];
}

// ================= FISHING CONTROLLER =================

export type FishingState =
  | 'idle'
  | 'waiting'
  | 'bite'
  | 'caught'
  | 'escaped';

export type FishingReward =
  | { type: 'fish'; item: Fish }
  | { type: 'ring'; item: Ring }
  | {
      type: 'treasure';
      item: typeof FISHING_TREASURES[number];
    };

export class FishingController {
  private state: FishingState = 'idle';
  private biteAt = 0;
  private biteExpiresAt = 0;

  public level = 1;
  public xp = 0;
  public totalCaught = 0;

  private rod = FISHING_RODS[0];
  private bonusLuck = 0;

  getState(): FishingState {
    return this.state;
  }

  getRequiredXP(): number {
    return this.level * 100;
  }

  equipRod(rod: FishingRod): boolean {
    if (this.state === 'waiting' ||
        this.state === 'bite') {
      return false;
    }

    if (this.level < rod.requiredLevel) {
      return false;
    }

    this.rod = rod;
    return true;
  }

  setRingBonuses(stats: RingStats): void {
    this.bonusLuck =
      stats.luck + stats.fishingLuck;
  }

  cast(nowMs: number): boolean {
    if (this.state === 'waiting' ||
        this.state === 'bite') {
      return false;
    }

    const waitTime =
      (3000 + Math.random() * 7000) /
      this.rod.speed;

    this.biteAt = nowMs + waitTime;
    this.biteExpiresAt = this.biteAt + 2000;
    this.state = 'waiting';

    return true;
  }

  update(nowMs: number): void {
    if (this.state === 'waiting' &&
        nowMs >= this.biteAt) {
      this.state = 'bite';
    }

    if (this.state === 'bite' &&
        nowMs > this.biteExpiresAt) {
      this.state = 'escaped';
    }
  }

  reel(nowMs: number): FishingReward | null {
    this.update(nowMs);

    if (this.state !== 'bite') {
      this.state = 'escaped';
      return null;
    }

    this.state = 'caught';
    this.totalCaught++;

    const luck =
      this.rod.luck +
      this.bonusLuck +
      this.level * 0.5;

    const rarity = rollRarity(luck);
    const rewardRoll = Math.random();

    // 5% chance to find a ring.
    if (rewardRoll < 0.05) {
      const ring = randomItem(
        RINGS.filter(r => r.rarity === rarity)
      );

      this.addXP(50);

      return {
        type: 'ring',
        item: {
          ...ring,
          stats: { ...ring.stats },
        },
      };
    }

    // 10% chance to find treasure.
    if (rewardRoll < 0.15) {
      const treasure = FISHING_TREASURES.find(
        t => t.rarity === rarity
      ) ?? FISHING_TREASURES[0];

      this.addXP(30);

      return {
        type: 'treasure',
        item: treasure,
      };
    }

    // Otherwise, catch a fish.
    const fish = randomItem(
      FISH.filter(f => f.rarity === rarity)
    );

    this.addXP(fish.xp);

    return {
      type: 'fish',
      item: fish,
    };
  }

  private addXP(amount: number): void {
    this.xp += amount;

    while (
      this.level < 100 &&
      this.xp >= this.getRequiredXP()
    ) {
      this.xp -= this.getRequiredXP();
      this.level++;
    }
  }

  reset(): void {
    this.state = 'idle';
    this.biteAt = 0;
    this.biteExpiresAt = 0;
  }
}

// ================= FISH INVENTORY =================

export class FishInventory {
  private inventory = new Map<string, number>();

  add(fish: Fish, quantity = 1): void {
    if (!Number.isInteger(quantity) ||
        quantity <= 0) return;

    const current =
      this.inventory.get(fish.id) ?? 0;

    this.inventory.set(
      fish.id,
      current + quantity
    );
  }

  sell(fishId: string, quantity = 1): number {
    if (!Number.isInteger(quantity) ||
        quantity <= 0) return 0;

    const fish = FISH.find(
      f => f.id === fishId
    );

    const owned =
      this.inventory.get(fishId) ?? 0;

    if (!fish || owned < quantity) return 0;

    if (owned === quantity) {
      this.inventory.delete(fishId);
    } else {
      this.inventory.set(
        fishId,
        owned - quantity
      );
    }

    return fish.price * quantity;
  }

  getItems() {
    return [...this.inventory.entries()].map(
      ([id, quantity]) => ({
        fish: FISH.find(f => f.id === id),
        quantity,
      })
    );
  }
}


<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<title>Pixel Dungeon Graphics and Shop</title>
<style>
html,body{margin:0;height:100%;overflow:hidden;background:#1d6fa5;
 touch-action:none;user-select:none;-webkit-user-select:none}
canvas{width:100%;height:100%;display:block;image-rendering:pixelated}
</style>
</head>
<body>
<canvas id="game"></canvas>
<script>
/* ================= DATA ================= */
const TYPES = ['sword','axe','spear','hammer'];
const PREFIX = ['Wooden','Stone','Copper','Iron','Bronze','Steel','Silver','Jade',
  'Ruby','Sapphire','Emerald','Frost','Flame','Storm','Shadow','Golden','Crystal',
  'Ghost','Dragon','Phoenix','Ocean','Thunder','Abyss','Eclipse','Celestial',
  'Titan','Soul','Infinity','Cosmic','Void'];

// 120 weapons: 4 types x 30 tiers. Top 6 tiers of each type cost gems only.
const WEAPONS = [];
TYPES.forEach(type => PREFIX.forEach((p, i) => {
  const coins = i < 24 ? Math.round(40 * Math.pow(1.24, i) / 10) * 10 : null;
  const gems = i < 24 ? Math.max(1, Math.round(coins / 120)) : 20 + (i - 24) * 10;
  WEAPONS.push({
    id: WEAPONS.length, type, tier: i,
    name: p + ' ' + type[0].toUpperCase() + type.slice(1),
    color: 'hsl(' + (i * 12) + ',80%,65%)', coins, gems
  });
}));

// 4 armors
const ARMORS = [
  {name:'Cloth Armor',  color:'#c9ced6', coins:0,     gems:0},
  {name:'Chain Armor',  color:'#4aa8ff', coins:400,   gems:4},
  {name:'Knight Armor', color:'#b56cff', coins:2500,  gems:25},
  {name:'Dragon Armor', color:'#ffc738', coins:12000, gems:120}
];
ARMORS.forEach((a, i) => a.id = i);

/* ================= SAVE / WALLET ================= */
const Save = {coins:200, gems:5, ownW:{0:1}, ownA:{0:1}, eqW:0, eqA:0};
try { Object.assign(Save, JSON.parse(localStorage.getItem('pdSave') || '{}')); } catch (e) {}
function persist() { try { localStorage.setItem('pdSave', JSON.stringify(Save)); } catch (e) {} }

/* ================= GRAPHICS ================= */
const Gfx = {
  t: 0,
  rect(g,x,y,w,h,c){ g.fillStyle=c; g.fillRect(Math.round(x),Math.round(y),w,h); },
  oval(g,x,y,rx,ry,c){ g.fillStyle=c; g.beginPath(); g.ellipse(x,y,rx,ry,0,0,7); g.fill(); },
  text(g,s,x,y,c,align){
    g.fillStyle=c||'#fff'; g.font='8px monospace'; g.textAlign=align||'left';
    g.fillText(s,x,y); g.textAlign='left';
  },
  coin(g,x,y){ this.oval(g,x,y,4,4,'#ffc738'); this.rect(g,x-1,y-2,2,4,'#b8860b'); },
  gem(g,x,y){ this.rect(g,x-3,y-2,6,4,'#ff7be5'); this.rect(g,x-1,y-4,2,8,'#ffb3f0'); },

  water(g,w,h,t){
    this.rect(g,0,0,w,h,'#1d6fa5');
    for (let i=0;i<60;i++)
      this.rect(g,(i*97+t*8)%w,(i*53)%h+Math.sin(t*2+i)*2,7,1,'#7cc6e8');
  },

  island(g,x,y,r,type,t){
    const top={forest:'#5cbf4a',desert:'#e8d07a',snow:'#dfeef5',void:'#6b5a7a'}[type];
    this.oval(g,x,y+12,r+4+Math.sin(t*2),r*.77+4,'#bfe8ff');
    this.oval(g,x,y+9,r,r*.77,'#7a5232');
    this.oval(g,x,y,r,r*.77,top);
    for (let k=0;k<7;k++){
      const px=x+Math.cos(k*2.4)*r*.7, py=y+Math.sin(k*2.4)*r*.5, s=Math.sin(t*2+k);
      if (type==='forest'){ this.rect(g,px,py-6,2,7,'#5a3b22'); this.rect(g,px-4+s,py-13,10,8,'#2f7d46'); }
      else if (type==='desert'){ this.rect(g,px,py-10,3,11,'#3f8f4f'); this.rect(g,px-3,py-7,9,2,'#3f8f4f'); }
      else if (type==='snow'){ this.rect(g,px-4+s,py-6,10,4,'#3d6f6a'); this.rect(g,px-2+s,py-10,6,4,'#fff'); }
      else { this.rect(g,px,py-8+s*3,4,8,'#c77dff'); }
    }
  },

  bridge(g,x1,y1,x2,y2){
    for (let i=0;i<=40;i++){
      const k=i/40;
      this.rect(g,x1+(x2-x1)*k-4,y1+(y2-y1)*k-9,8,18,i%2?'#8a5a32':'#a06c3e');
    }
  },

  weapon(g,x,y,ang,wp){
    g.save(); g.translate(x,y); g.rotate(ang);
    this.rect(g,3,-1,wp.type==='spear'?18:9,2,'#6b4526');
    if (wp.type==='sword'){ this.rect(g,8,-2,12,4,wp.color); this.rect(g,7,-4,2,8,'#444'); }
    if (wp.type==='axe')   this.rect(g,10,-7,5,9,wp.color);
    if (wp.type==='spear') this.rect(g,21,-2,6,4,wp.color);
    if (wp.type==='hammer')this.rect(g,11,-5,7,10,wp.color);
    if (wp.tier>=12) this.rect(g,12+Math.sin(this.t*4+wp.tier)*5,-1,2,2,'#fff');
    g.restore();
  },

  // a = armor id 0-3, w = weapon id 0-119
  hero(g,x,y,t,anim,a,w){
    const c=ARMORS[a].color, wp=WEAPONS[w];
    const step=anim==='walk'?Math.sin(t*12)*2:0;
    const bob=anim==='idle'?Math.sin(t*3):0;
    this.oval(g,x,y+8,7,3,'#0004');
    if (anim==='dash') for (let i=1;i<4;i++)
      this.rect(g,x-4-i*7,y-8,8,14,'rgba(255,255,255,'+(.4-i*.1)+')');
    this.rect(g,x-4,y+3+step,3,5,'#222');
    this.rect(g,x+1,y+3-step,3,5,'#222');
    this.rect(g,x-5,y-4+bob,10,8,c);
    if (a>=2){ this.rect(g,x-7,y-5+bob,3,4,c); this.rect(g,x+4,y-5+bob,3,4,c); }
    this.rect(g,x-4,y-11+bob,8,7,'#f0c49a');
    this.rect(g,x-5,y-13+bob,10,4,c);
    this.rect(g,x+1,y-8+bob,2,2,'#000');
    const top=y-13+bob;
    if (a===1) this.rect(g,x-1,top-4,3,4,'#e8434f');
    if (a===2){ this.rect(g,x-7,top-3,2,5,'#fff'); this.rect(g,x+5,top-3,2,5,'#fff'); }
    if (a===3) for (const i of [-5,-1,3]) this.rect(g,x+i,top-3,2,3,'#ffe34d');
    const swing=anim==='attack'?-1.6+((t*3)%1)*3:.6;
    this.weapon(g,x,y+bob,swing,wp);
    if (anim==='block') this.rect(g,x+6,y-7,4,13,'#9fd8ff');
  },

  enemy(g,x,y,t,warning){
    const bob=Math.sin(t*6+x)*1.5;
    this.oval(g,x,y+6,7,3,'#0004');
    this.rect(g,x-6,y-7+bob,12,12,warning?'#ff3b3b':'#8b3fd1');
    this.rect(g,x-4,y-4+bob,2,3,'#000');
    this.rect(g,x+2,y-4+bob,2,3,'#000');
    if (warning) this.rect(g,x-1,y-19,3,7,'#fff');
  },

  shopRect(W,H){ return {x:W/2-18,y:H-52,w:36,h:36}; },

  shopIcon(g,W,H,t,pressed){
    const r=this.shopRect(W,H), x=r.x, y=r.y+(pressed?2:0);
    this.rect(g,x-2,y-2,r.w+4,r.h+4,'#000');
    this.rect(g,x,y,r.w,r.h,'#2b2f4a');
    this.rect(g,x,y,r.w,2,'#5a6196');
    for (let i=0;i<6;i++) this.rect(g,x+3+i*5,y+4,5,6,i%2?'#fff':'#e8434f');
    this.rect(g,x+3,y+10,30,2,'#8f2430');
    this.rect(g,x+4,y+22,28,8,'#a06c3e');
    this.rect(g,x+4,y+22,28,2,'#c98d52');
    const b=Math.sin(t*4)*2;
    this.oval(g,x+18,y+17+b,4,4,'#ffc738');
    this.rect(g,x+17,y+15+b,2,4,'#b8860b');
    this.text(g,'SHOP',x+18,H-7,'#fff','center');
  }
};

/* ================= SHOP LOGIC ================= */
const Shop = {open:false, tab:'weapons', page:0, toast:'', toastT:0, hits:[]};
let pops = [], taps = 0;

function hit(x,y,w,h,fn){ Shop.hits.push({x,y,w,h,fn}); }
function say(m){ Shop.toast=m; Shop.toastT=2; }
function fmt(n){ return n.toLocaleString('en-US'); }

function earn(n,cur,x,y){
  Save[cur]+=n; persist();
  pops.push({s:'+'+n+(cur==='coins'?' coins':' gem'),x,y,life:1,c:cur==='coins'?'#ffc738':'#ff7be5'});
}
function buy(kind,item,cur){
  const own=kind==='w'?Save.ownW:Save.ownA, price=item[cur];
  if (price==null) return say('Not sold for '+cur);
  if (Save[cur]<price) return say('Not enough '+cur);
  Save[cur]-=price; own[item.id]=1;
  if (kind==='w') Save.eqW=item.id; else Save.eqA=item.id;
  persist(); say('Bought '+item.name);
}
function equip(kind,id){
  if (kind==='w') Save.eqW=id; else Save.eqA=id;
  persist();
}

/* ================= SHOP DRAWING ================= */
function priceBtn(g,x,y,w,h,price,cur,fn){
  const base=cur==='coins'?'#8a6a12':'#7a2a8a';
  Gfx.rect(g,x,y,w,h,price==null?'#444':base);
  if (price!=null && Save[cur]<price) Gfx.rect(g,x,y,w,h,'rgba(0,0,0,.45)');
  if (cur==='coins') Gfx.coin(g,x+8,y+h/2); else Gfx.gem(g,x+8,y+h/2);
  Gfx.text(g,price==null?'--':fmt(price),x+15,y+h/2+3,'#fff');
  if (price!=null) hit(x,y,w,h,fn);
}

function drawRow(g,item,kind,x,y,w,h){
  const own=(kind==='w'?Save.ownW:Save.ownA)[item.id];
  const eq=(kind==='w'?Save.eqW:Save.eqA)===item.id;
  Gfx.rect(g,x,y,w,h,eq?'#3b4a2e':'#2d325a');
  if (kind==='w') Gfx.weapon(g,x+8,y+h/2+6,-0.7,item);
  else Gfx.hero(g,x+16,y+h/2+2,0,'idle',item.id,Save.eqW);
  Gfx.text(g,item.name,x+36,y+12,'#fff');
  Gfx.text(g,kind==='w'?'Tier '+(item.tier+1):'Armor',x+36,y+23,'#9aa3d6');
  const bw=58, bh=18, by=y+(h-bh)/2;
  if (own){
    Gfx.rect(g,x+w-bw-4,by,bw,bh,eq?'#555':'#4caf50');
    Gfx.text(g,eq?'Equipped':'Equip',x+w-bw/2-4,by+12,'#fff','center');
    if (!eq) hit(x+w-bw-4,by,bw,bh,()=>equip(kind,item.id));
  } else {
    priceBtn(g,x+w-bw-4,by,bw,bh,item.gems,'gems',()=>buy(kind,item,'gems'));
    priceBtn(g,x+w-2*bw-8,by,bw,bh,item.coins,'coins',()=>buy(kind,item,'coins'));
  }
}

function drawShop(g,W,H){
  const px=16, py=14, pw=W-32, ph=H-84;
  Gfx.rect(g,px-2,py-2,pw+4,ph+4,'#000');
  Gfx.rect(g,px,py,pw,ph,'#232743');
  Gfx.rect(g,px,py,pw,2,'#5a6196');
  [['weapons','Weapons',px+8],['armor','Armor',px+70]].forEach(([id,label,tx])=>{
    const on=Shop.tab===id;
    Gfx.rect(g,tx,py+8,56,14,on?'#ffc738':'#3a4070');
    Gfx.text(g,label,tx+28,py+18,on?'#000':'#fff','center');
    hit(tx,py+8,56,14,()=>{Shop.tab=id;Shop.page=0;});
  });
  Gfx.rect(g,px+pw-22,py+8,14,14,'#e8434f');
  Gfx.text(g,'X',px+pw-15,py+18,'#fff','center');
  hit(px+pw-22,py+8,14,14,()=>{Shop.open=false;});

  const kind=Shop.tab==='weapons'?'w':'a';
  const list=kind==='w'?WEAPONS:ARMORS;
  const rowH=34, per=Math.max(1,Math.floor((ph-50)/rowH));
  const pages=Math.max(1,Math.ceil(list.length/per));
  Shop.page=Math.min(Shop.page,pages-1);
  list.slice(Shop.page*per,Shop.page*per+per).forEach((item,i)=>
    drawRow(g,item,k
