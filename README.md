# PixelDungeon


/* =====================================================
   PIXEL DUNGEON — COMPLETE EQUIPMENT & FISHING SYSTEM

   120 weapons
   60 full armor sets
   60 rings
   24 fish
   6 fishing rods
   5 fishing treasures

   275 total items
   T1–T5 equipment upgrades

   No animations, characters, monsters or maps.
   ===================================================== */

// ================= RARITIES =================

export const RARITIES = [
  "common",
  "uncommon",
  "rare",
  "epic",
  "legendary",
  "mythic"
] as const;

export type Rarity = typeof RARITIES[number];

export const RARITY_COLORS = {
  common: "#999999",
  uncommon: "#55cc66",
  rare: "#4488ff",
  epic: "#aa55ff",
  legendary: "#ffaa22",
  mythic: "#ff3355"
};

export const RARITY_WEIGHTS = [
  55, 27, 12, 4.5, 1.3, 0.2
];

export type Tier = 1 | 2 | 3 | 4 | 5;

export const TIER_MULTIPLIERS = {
  1: 1,
  2: 1.25,
  3: 1.5,
  4: 1.75,
  5: 2
};

// ================= ITEM TYPES =================

export type ItemType =
  | "weapon"
  | "armor"
  | "ring"
  | "fish"
  | "rod"
  | "treasure";

export interface Stats {
  damage: number;
  defense: number;
  health: number;
  stamina: number;
  speed: number;
  luck: number;
  criticalChance: number;
  criticalDamage: number;
  fishingLuck: number;
}

export interface Item {
  id: string;
  name: string;
  type: ItemType;
  rarity: Rarity;
  tier: Tier;
  stats: Stats;
  sellPrice: number;
  attackSpeed?: number;
  attackRange?: number;
  weaponType?: string;
  fishingSpeed?: number;
  requiredLevel?: number;
  fishingXP?: number;
  purchasePrice?: number;
}

export function emptyStats(): Stats {
  return {
    damage: 0,
    defense: 0,
    health: 0,
    stamina: 0,
    speed: 0,
    luck: 0,
    criticalChance: 0,
    criticalDamage: 0,
    fishingLuck: 0
  };
}

const POWER = [10, 22, 45, 85, 150, 260];

// ================= 120 WEAPONS =================

const WEAPON_NAMES: string[][] = [
  // COMMON
  [
    "Iron Sword",
    "Wooden Club",
    "Stone Axe",
    "Rusty Dagger",
    "Bronze Spear",
    "Training Blade",
    "Iron Hammer",
    "Oak Staff",
    "Copper Sword",
    "Stone Scythe",
    "Iron Katana",
    "Wooden Wand",
    "Bronze Mace",
    "Hunter Bow",
    "Iron Greatsword",
    "Copper Daggers",
    "Traveler Blade",
    "Guard Halberd",
    "Iron Saber",
    "Broken Claymore"
  ],

  // UNCOMMON
  [
    "Steel Sword",
    "Forest Axe",
    "Shadow Daggers",
    "Emerald Spear",
    "Silver Hammer",
    "Hunter Scythe",
    "Wind Katana",
    "Oakheart Staff",
    "Jade Wand",
    "Steel Greatsword",
    "Silver Saber",
    "Venom Blade",
    "River Trident",
    "Guardian Mace",
    "Storm Bow",
    "Forest Halberd",
    "Wolf Fang",
    "Moon Blade",
    "Spirit Claymore",
    "Thorn Whip"
  ],

  // RARE
  [
    "Frost Scythe",
    "Crystal Sword",
    "Thunder Axe",
    "Ghost Daggers",
    "Ruby Spear",
    "Glacier Hammer",
    "Sapphire Katana",
    "Tidal Staff",
    "Crystal Wand",
    "Ice Greatsword",
    "Phantom Saber",
    "Lightning Blade",
    "Ocean Trident",
    "Titan Mace",
    "Frost Bow",
    "Crystal Halberd",
    "Dragon Fang",
    "Lunar Blade",
    "Spirit Claymore",
    "Spectral Whip"
  ],

  // EPIC
  [
    "Ember Axe",
    "Shadow Sword",
    "Inferno Scythe",
    "Phantom Daggers",
    "Obsidian Spear",
    "Titan Hammer",
    "Storm Katana",
    "Celestial Staff",
    "Inferno Wand",
    "Abyss Greatsword",
    "Eclipse Saber",
    "Soul Blade",
    "Leviathan Trident",
    "Obsidian Mace",
    "Shadow Bow",
    "Infernal Halberd",
    "Demon Fang",
    "Bloodmoon Blade",
    "Nightfall Claymore",
    "Abyssal Whip"
  ],

  // LEGENDARY
  [
    "Storm Blade",
    "Golden Hand",
    "Phoenix Scythe",
    "Dragon Daggers",
    "Solar Spear",
    "Thunderlord Hammer",
    "Divine Katana",
    "Ancient Staff",
    "Phoenix Wand",
    "King Greatsword",
    "Eternal Saber",
    "Sunfire Blade",
    "Poseidon Trident",
    "Golden Mace",
    "Celestial Bow",
    "Royal Halberd",
    "Dragonheart Fang",
    "Heaven Blade",
    "Emperor Claymore",
    "Infinity Whip"
  ],

  // MYTHIC
  [
    "Void Hammer",
    "Cosmic Sword",
    "Reaper Scythe",
    "Reality Daggers",
    "Galaxy Spear",
    "Worldbreaker Hammer",
    "Infinity Katana",
    "Creation Staff",
    "Chaos Wand",
    "Eternity Greatsword",
    "Void Saber",
    "Universal Blade",
    "Abyssal Trident",
    "Divine Mace",
    "Nebula Bow",
    "Cosmic Halberd",
    "Ancient Dragon Fang",
    "Singularity Blade",
    "Forgotten Claymore",
    "Reality Whip"
  ]
];

const WEAPON_CLASSES = [
  { name: "sword", damage: 1, speed: 1.2, range: 2 },
  { name: "daggers", damage: 0.7, speed: 2, range: 1.5 },
  { name: "axe", damage: 1.5, speed: 0.7, range: 2.5 },
  { name: "scythe", damage: 1.3, speed: 0.9, range: 3 },
  { name: "spear", damage: 1.1, speed: 1, range: 4 },
  { name: "hammer", damage: 1.8, speed: 0.5, range: 2.5 },
  { name: "katana", damage: 1, speed: 1.5, range: 2.5 },
  { name: "staff", damage: 1.2, speed: 0.8, range: 7 },
  { name: "wand", damage: 0.8, speed: 1.7, range: 6 },
  { name: "greatsword", damage: 1.6, speed: 0.6, range: 3 },
  { name: "saber", damage: 1, speed: 1.4, range: 2 },
  { name: "trident", damage: 1.3, speed: 0.9, range: 4 },
  { name: "mace", damage: 1.4, speed: 0.8, range: 2 },
  { name: "bow", damage: 0.9, speed: 1.1, range: 10 },
  { name: "halberd", damage: 1.4, speed: 0.8, range: 4 },
  { name: "whip", damage: 0.8, speed: 1.6, range: 5 },
  { name: "club", damage: 1.2, speed: 0.8, range: 2 }
];

function getWeaponClass(name: string) {
  const lower = name.toLowerCase();

  const sorted = [...WEAPON_CLASSES].sort(
    (a, b) => b.name.length - a.name.length
  );

  return sorted.find(w =>
    lower.includes(w.name)
  ) ?? WEAPON_CLASSES[0];
}

export const WEAPONS: Item[] = RARITIES.flatMap(
  (rarity, r) =>
    WEAPON_NAMES[r].map((name, i) => {
      const weapon = getWeaponClass(name);
      const stats = emptyStats();

      stats.damage = Math.round(
        POWER[r] * weapon.damage * (1 + i * 0.025)
      );

      stats.criticalChance = 5 + r * 2;
      stats.criticalDamage = 50 + r * 10;

      return {
        id: `weapon_${r}_${i}`,
        name,
        type: "weapon",
        rarity,
        tier: 1,
        stats,
        weaponType: weapon.name,
        attackSpeed: weapon.speed,
        attackRange: weapon.range,
        sellPrice: POWER[r] * 15 + i * 5
      };
    })
);

// ================= 60 ARMOR SETS =================
// Each complete armor set is ONE inventory item.

const ARMOR_NAMES: string[][] = [
  [
    "Iron Armor",
    "Leather Armor",
    "Traveler Armor",
    "Bronze Armor",
    "Stone Armor",
    "Guard Armor",
    "Scout Armor",
    "Copper Armor",
    "Knight Armor",
    "Woodland Armor"
  ],
  [
    "Steel Armor",
    "Forest Armor",
    "Hunter Armor",
    "Silver Armor",
    "Emerald Armor",
    "Wolf Armor",
    "Wind Armor",
    "Guardian Armor",
    "Spirit Armor",
    "Jade Armor"
  ],
  [
    "Crystal Armor",
    "Frost Armor",
    "Ghost Armor",
    "Ruby Armor",
    "Sapphire Armor",
    "Thunder Armor",
    "Glacier Armor",
    "Phantom Armor",
    "Tidal Armor",
    "Dragon Scale Armor"
  ],
  [
    "Shadow Armor",
    "Inferno Armor",
    "Titan Armor",
    "Obsidian Armor",
    "Eclipse Armor",
    "Celestial Armor",
    "Abyss Armor",
    "Leviathan Armor",
    "Storm Armor",
    "Nightfall Armor"
  ],
  [
    "Solar Armor",
    "Golden King Armor",
    "Phoenix Armor",
    "Dragonheart Armor",
    "Eternal Armor",
    "Ancient Armor",
    "Thunderlord Armor",
    "Divine Armor",
    "Royal Armor",
    "Infinity Armor"
  ],
  [
    "Void Armor",
    "Cosmic Armor",
    "Galaxy Armor",
    "Reality Armor",
    "Creation Armor",
    "Chaos Armor",
    "Eternity Armor",
    "Singularity Armor",
    "Forgotten Emperor Armor",
    "Universal Guardian Armor"
  ]
];

export const ARMOR: Item[] = RARITIES.flatMap(
  (rarity, r) =>
    ARMOR_NAMES[r].map((name, i) => {
      const stats = emptyStats();

      stats.defense = Math.round(
        POWER[r] * (1 + i * 0.05)
      );

      stats.health = POWER[r] * 3;
      stats.stamina = POWER[r];

      if (i % 3 === 0) {
        stats.speed = r + 1;
      }

      if (r >= 3) {
        stats.luck = r * 2;
      }

      return {
        id: `armor_${r}_${i}`,
        name,
        type: "armor",
        rarity,
        tier: 1,
        stats,
        sellPrice: POWER[r] * 25 + i * 10
      };
    })
);

// ================= 60 RINGS =================

const RING_NAMES: string[][] = [
  [
    "Copper Ring",
    "Iron Ring",
    "Stone Ring",
    "Woodland Ring",
    "Power Ring",
    "Guard Ring",
    "Swift Ring",
    "Vital Ring",
    "River Ring",
    "Traveler Ring"
  ],
  [
    "Silver Ring",
    "Emerald Ring",
    "Hunter Ring",
    "Oak Ring",
    "Spirit Ring",
    "Wind Ring",
    "Fortune Ring",
    "Guardian Ring",
    "Ocean Ring",
    "Moonstone Ring"
  ],
  [
    "Sapphire Ring",
    "Ruby Ring",
    "Frost Ring",
    "Thunder Ring",
    "Shiny Power Ring",
    "Ghost Ring",
    "Crystal Ring",
    "Tidal Ring",
    "Phantom Ring",
    "Dragon Scale Ring"
  ],
  [
    "Shadow Ring",
    "Inferno Ring",
    "Storm Ring",
    "Titan Ring",
    "Amethyst Ring",
    "Bloodstone Ring",
    "Abyss Ring",
    "Celestial Ring",
    "Leviathan Ring",
    "Eclipse Ring"
  ],
  [
    "Golden King Ring",
    "Phoenix Ring",
    "Dragonheart Ring",
    "Eternal Ring",
    "Sunfire Ring",
    "Ancient Ring",
    "Soul Ring",
    "Thunderlord Ring",
    "Poseidon Ring",
    "Infinity Ring"
  ],
  [
    "Void Emperor Ring",
    "Ring of Creation",
    "Cosmic Ring",
    "Ring of Eternity",
    "Galaxy Ring",
    "Divine Ring",
    "Ring of Chaos",
    "Reality Ring",
    "Abyssal Ocean Ring",
    "Ring of the Forgotten God"
  ]
];

const RING_STAT_TYPES: (keyof Stats)[] = [
  "damage",
  "defense",
  "health",
  "stamina",
  "luck",
  "speed",
  "criticalChance",
  "criticalDamage",
  "fishingLuck",
  "damage"
];

export const RINGS: Item[] = RARITIES.flatMap(
  (rarity, r) =>
    RING_NAMES[r].map((name, i) => {
      const stats = emptyStats();
      const power = Math.round(POWER[r] * 0.4);

      let stat = RING_STAT_TYPES[i];

      if (name.includes("Power")) stat = "damage";
      if (name.includes("Guard")) stat = "defense";
      if (name.includes("Swift")) stat = "speed";
      if (name.includes("Vital")) stat = "health";

      stats[stat] =
        stat === "health" ? power * 4 :
        stat === "speed" ? power * 0.15 :
        stat === "criticalChance" ? power * 0.2 :
        power;

      if (r >= 3) {
        stats.stamina += Math.round(power / 2);
      }

      return {
        id: `ring_${r}_${i}`,
        name,
        type: "ring",
        rarity,
        tier: 1,
        stats,
        sellPrice: POWER[r] * 20
      };
    })
);

// ================= FISHING RODS =================

const ROD_NAMES = [
  "Wooden Rod",
  "Iron Rod",
  "Crystal Rod",
  "Phantom Rod",
  "Golden Rod",
  "Cosmic Rod"
];

const ROD_LEVELS = [1, 5, 10, 20, 35, 50];
const ROD_PRICES = [0, 500, 2500, 10000, 50000, 250000];
const ROD_LUCK = [0, 10, 25, 45, 75, 120];
const ROD_SPEED = [1, 1.2, 1.5, 1.8, 2.2, 3];

export const FISHING_RODS: Item[] = RARITIES.map(
  (rarity, r) => ({
    id: `rod_${r}`,
    name: ROD_NAMES[r],
    type: "rod",
    rarity,
    tier: 1,
    stats: {
      ...emptyStats(),
      fishingLuck: ROD_LUCK[r]
    },
    fishingSpeed: ROD_SPEED[r],
    requiredLevel: ROD_LEVELS[r],
    purchasePrice: ROD_PRICES[r],
    sellPrice: Math.floor(ROD_PRICES[r] / 2)
  })
);

// ================= 24 FISH =================

const FISH_NAMES = [
  ["Minnow", "Bluegill", "Carp", "Perch"],
  ["Bass", "Trout", "Catfish", "Silver Salmon"],
  ["Crystal Koi", "Icefin", "Golden Trout", "Thunder Eel"],
  ["Ghost Fish", "Lavafin", "Shadow Shark", "Phantom Koi"],
  ["Golden Leviathan", "Phoenix Fish", "Dragonfish", "Celestial Ray"],
  ["Void Leviathan", "Cosmic Koi", "Galaxy Shark", "Ancient Serpent"]
];

const FISH_PRICES = [
  10, 40, 150, 600, 2500, 15000
];

const FISH_XP = [
  5, 15, 40, 100, 250, 1000
];

export const FISH: Item[] = RARITIES.flatMap(
  (rarity, r) =>
    FISH_NAMES[r].map((name, i) => ({
      id: `fish_${r}_${i}`,
      name,
      type: "fish",
      rarity,
      tier: 1,
      stats: emptyStats(),
      sellPrice: FISH_PRICES[r],
      fishingXP: FISH_XP[r]
    }))
);

// ================= FISHING TREASURES =================

const TREASURE_NAMES = [
  "Lost Coin Pouch",
  "Sunken Chest",
  "Ancient Pearl",
  "Golden Relic",
  "Cosmic Pearl"
];

const TREASURE_VALUES = [
  100, 500, 2000, 10000, 50000
];

export const TREASURES: Item[] = TREASURE_NAMES.map(
  (name, i) => ({
    id: `treasure_${i}`,
    name,
    type: "treasure",
    rarity: RARITIES[i + 1],
    tier: 1,
    stats: emptyStats(),
    sellPrice: TREASURE_VALUES[i]
  })
);

// ================= COMPLETE CATALOG =================

export const ALL_ITEMS: Item[] = [
  ...WEAPONS,
  ...ARMOR,
  ...RINGS,
  ...FISHING_RODS,
  ...FISH,
  ...TREASURES
];

export const ITEM_DATABASE = new Map(
  ALL_ITEMS.map(item => [item.id, item])
);

export function cloneItem(item: Item): Item {
  return {
    ...item,
    stats: { ...item.stats }
  };
}

export function getItem(id: string): Item {
  const item = ITEM_DATABASE.get(id);

  if (!item) {
    throw new Error(`Unknown item: ${id}`);
  }

  return cloneItem(item);
}

// ================= ITEM UPGRADES =================

export function canUpgrade(item: Item): boolean {
  return (
    ["weapon", "armor", "ring"].includes(item.type)
    && item.tier < 5
  );
}

export function getUpgradeCost(item: Item): number {
  if (!canUpgrade(item)) return 0;

  const base = getItem(item.id);

  return Math.round(
    base.sellPrice * item.tier * 2
  );
}

export function createTierItem(
  id: string,
  tier: Tier
): Item {
  const base = getItem(id);

  if (
    !["weapon", "armor", "ring"].includes(base.type)
    && tier !== 1
  ) {
    throw new Error("Item cannot be upgraded");
  }

  const multiplier = TIER_MULTIPLIERS[tier];

  for (const key of Object.keys(base.stats) as
    (keyof Stats)[]) {
    base.stats[key] = Math.round(
      base.stats[key] * multiplier * 100
    ) / 100;
  }

  base.tier = tier;
  base.sellPrice = Math.round(
    base.sellPrice * multiplier
  );

  return base;
}

// ================= INVENTORY =================

export interface InventoryEntry {
  instanceId: string;
  item: Item;
  quantity: number;
}

export type EquipmentSlot =
  | "weapon"
  | "armor"
  | "ring1"
  | "ring2"
  | "rod";

export class Inventory {
  private entries = new Map<string, InventoryEntry>();
  private nextId = 1;

  public gold = 0;
  public capacity = 200;

  public equipped: Record<
    EquipmentSlot,
    string | null
  > = {
    weapon: null,
    armor: null,
    ring1: null,
    ring2: null,
    rod: null
  };

  add(item: Item, quantity = 1): string | null {
    if (
      !Number.isInteger(quantity) ||
      quantity <= 0
    ) return null;

    const stackable = [
      "fish",
      "treasure"
    ].includes(item.type);

    if (stackable) {
      for (const entry of this.entries.values()) {
        if (
          entry.item.id === item.id &&
          entry.item.tier === item.tier
        ) {
          entry.quantity += quantity;
          return entry.instanceId;
        }
      }
    }

    if (!stackable && quantity !== 1) return null;

    if (this.entries.size >= this.capacity) {
      return null;
    }

    const instanceId = `item_${this.nextId++}`;

    this.entries.set(instanceId, {
      instanceId,
      item: cloneItem(item),
      quantity
    });

    return instanceId;
  }

  getItems(): InventoryEntry[] {
    return [...this.entries.values()].map(
      entry => ({
        ...entry,
        item: cloneItem(entry.item)
      })
    );
  }

  getEntry(id: string): InventoryEntry | null {
    const entry = this.entries.get(id);

    return entry
      ? { ...entry, item: cloneItem(entry.item) }
      : null;
  }

  equip(
    instanceId: string,
    slot: EquipmentSlot
  ): boolean {
    const entry = this.entries.get(instanceId);

    if (!entry) return false;

    const requiredType =
      slot === "ring1" || slot === "ring2"
        ? "ring"
        : slot;

    if (entry.item.type !== requiredType) {
      return false;
    }

    // One item cannot occupy multiple slots.
    for (const key of Object.keys(this.equipped) as
      EquipmentSlot[]) {
      if (this.equipped[key] === instanceId) {
        this.equipped[key] = null;
      }
    }

    this.equipped[slot] = instanceId;
    return true;
  }

  unequip(slot: EquipmentSlot): void {
    this.equipped[slot] = null;
  }

  getEquippedItem(
    slot: EquipmentSlot
  ): Item | null {
    const id = this.equipped[slot];

    return id
      ? this.getEntry(id)?.item ?? null
      : null;
  }

  sell(instanceId: string, quantity = 1): number {
    const entry = this.entries.get(instanceId);

    if (!entry) return 0;

    if (
      !Number.isInteger(quantity) ||
      quantity <= 0 ||
      quantity > entry.quantity
    ) return 0;

    if (
      Object.values(this.equipped).includes(instanceId)
    ) return 0;

    const value = entry.item.sellPrice * quantity;

    entry.quantity -= quantity;
    this.gold += value;

    if (entry.quantity === 0) {
      this.entries.delete(instanceId);
    }

    return value;
  }

  upgrade(instanceId: string): boolean {
    const entry = this.entries.get(instanceId);

    if (!entry || !canUpgrade(entry.item)) {
      return false;
    }

    const cost = getUpgradeCost(entry.item);

    if (this.gold < cost) return false;

    const upgraded = createTierItem(
      entry.item.id,
      (entry.item.tier + 1) as Tier
    );

    this.gold -= cost;
    entry.item = upgraded;

    return true;
  }

  buyRod(rodId: string, fishingLevel: number): boolean {
    const rod = getItem(rodId);

    if (rod.type !== "rod") return false;

    if (fishingLevel < (rod.requiredLevel ?? 1)) {
      return false;
    }

    const cost = rod.purchasePrice ?? 0;

    if (this.gold < cost) return false;

    if (this.getItems().some(e => e.item.id === rodId)) {
      return false;
    }

    const id = this.add(rod);

    if (!id) return false;

    this.gold -= cost;

    return true;
  }

  getTotalStats(): Stats {
    const total = emptyStats();

    for (const slot of Object.keys(this.equipped) as
      EquipmentSlot[]) {
      if (slot === "rod") continue;

      const item = this.getEquippedItem(slot);

      if (!item) continue;

      for (const key of Object.keys(total) as
        (keyof Stats)[]) {
        total[key] += item.stats[key];
      }
    }

    total.criticalChance = Math.min(
      100,
      total.criticalChance
    );

    return total;
  }
}

// ================= GAME COMBAT CALCULATIONS =================

export function calculateDamage(
  baseDamage: number,
  stats: Stats
) {
  const critical =
    Math.random() * 100 < stats.criticalChance;

  let damage = baseDamage + stats.damage;

  if (critical) {
    damage *= 1 + stats.criticalDamage / 100;
  }

  return {
    damage: Math.max(0, Math.round(damage)),
    critical
  };
}

export function calculateDefense(
  incomingDamage: number,
  defense: number
): number {
  const reduction =
    100 / (100 + Math.max(0, defense));

  return Math.max(
    0,
    Math.round(incomingDamage * reduction)
  );
}

// ================= LOOT SYSTEM =================

export function rollRarity(luck = 0): Rarity {
  const safeLuck = Math.max(
    0,
    Math.min(200, luck)
  );

  const weights = RARITY_WEIGHTS.map(
    (weight, i) =>
      weight * (1 + safeLuck * i / 200)
  );

  let roll = Math.random() * weights.reduce(
    (sum, weight) => sum + weight,
    0
  );

  for (let i = 0; i < weights.length; i++) {
    roll -= weights[i];

    if (roll <= 0) return RARITIES[i];
  }

  return "common";
}

function randomItem<T>(items: T[]): T {
  if (!items.length) {
    throw new Error("Empty loot pool");
  }

  return items[
    Math.floor(Math.random() * items.length)
  ];
}

export function generateDungeonLoot(
  luck = 0,
  count = 1
): Item[] {
  const loot: Item[] = [];

  for (let i = 0; i < count; i++) {
    const rarity = rollRarity(luck);

    const pool = [
      ...WEAPONS,
      ...ARMOR,
      ...RINGS
    ].filter(item => item.rarity === rarity);

    loot.push(cloneItem(randomItem(pool)));
  }

  return loot;
}

// ================= FISHING SYSTEM =================

export type FishingState =
  | "idle"
  | "waiting"
  | "bite"
  | "caught"
  | "escaped";

export class FishingController {
  public level = 1;
  public xp = 0;
  public totalCaught = 0;

  private state: FishingState = "idle";
  private biteAt = 0;
  private biteExpiresAt = 0;
  private rod: Item = getItem("rod_0");

  constructor(private inventory: Inventory) {}

  getState(): FishingState {
    return this.state;
  }

  getRequiredXP(): number {
    return this.level * 100;
  }

  equipRod(instanceId: string): boolean {
    if (
      this.state === "waiting" ||
      this.state === "bite"
    ) return false;

    const entry = this.inventory.getEntry(instanceId);

    if (!entry || entry.item.type !== "rod") {
      return false;
    }

    if (this.level < (entry.item.requiredLevel ?? 1)) {
      return false;
    }

    if (!this.inventory.equip(instanceId, "rod")) {
      return false;
    }

    this.rod = entry.item;
    return true;
  }

  cast(nowMs: number, nearWater: boolean): boolean {
    if (!nearWater) return false;

    if (
      this.state === "waiting" ||
      this.state === "bite"
    ) return false;

    this.rod =
      this.inventory.getEquippedItem("rod")
      ?? getItem("rod_0");

    if (this.level < (this.rod.requiredLevel ?? 1)) {
      return false;
    }

    const speed = this.rod.fishingSpeed ?? 1;

    const wait =
      (3000 + Math.random() * 7000) / speed;

    this.biteAt = nowMs + wait;
    this.biteExpiresAt = this.biteAt + 2000;

    this.state = "waiting";
    return true;
  }

  update(nowMs: number): void {
    if (
      this.state === "waiting" &&
      nowMs >= this.biteAt
    ) {
      this.state = "bite";
    }

    if (
      this.state === "bite" &&
      nowMs > this.biteExpiresAt
    ) {
      this.state = "escaped";
    }
  }

  reel(nowMs: number): Item | null {
    this.update(nowMs);

    if (this.state !== "bite") {
      if (this.state === "waiting") {
        this.state = "escaped";
      }

      return null;
    }

    const stats = this.inventory.getTotalStats();

    const luck =
      stats.luck +
      stats.fishingLuck +
      this.rod.stats.fishingLuck +
      this.level * 0.5;

    const rarity = rollRarity(luck);
    const rewardRoll = Math.random();

    let reward: Item;

    // 5% ring, 10% treasure, 85% fish.
    // Rewards use in-game items only.

    if (rewardRoll < 0.05) {
      reward = randomItem(
        RINGS.filter(item => item.rarity === rarity)
      );
    } else if (rewardRoll < 0.15) {
      reward = TREASURES.find(
        item => item.rarity === rarity
      ) ?? TREASURES[0];
    } else {
      reward = randomItem(
        FISH.filter(item => item.rarity === rarity)
      );
    }

    const added = this.inventory.add(reward);

    if (!added) {
      this.state = "escaped";
      return null;
    }

    this.state = "caught";
    this.totalCaught++;

    this.addXP(reward.fishingXP ?? 30);

    return cloneItem(reward);
  }

  private addXP(amount: number): void {
    if (this.level >= 100) return;

    this.xp += amount;

    while (
      this.level < 100 &&
      this.xp >= this.getRequiredXP()
    ) {
      this.xp -= this.getRequiredXP();
      this.level++;
    }

    if (this.level === 100) {
      this.xp = 0;
    }
  }

  cancel(): void {
    this.state = "idle";
    this.biteAt = 0;
    this.biteExpiresAt = 0;
  }
}

// ================= ITEM SEARCH =================

export function searchItems(
  query: string,
  type?: ItemType,
  rarity?: Rarity
): Item[] {
  return ALL_ITEMS.filter(item =>
    item.name.toLowerCase().includes(
      query.toLowerCase()
    ) &&
    (!type || item.type === type) &&
    (!rarity || item.rarity === rarity)
  ).map(cloneItem);
}

// ================= STARTER INVENTORY =================

export function createStarterInventory(): Inventory {
  const inventory = new Inventory();

  const sword = inventory.add(getItem("weapon_0_0"));
  const armor = inventory.add(getItem("armor_0_0"));
  const rod = inventory.add(getItem("rod_0"));

  if (sword) inventory.equip(sword, "weapon");
  if (armor) inventory.equip(armor, "armor");
  if (rod) inventory.equip(rod, "rod");

  inventory.gold = 100;

  return inventory;
}

// ================= SYSTEM INITIALIZATION =================

export function createEquipmentSystem() {
  const inventory = createStarterInventory();
  const fishing = new FishingController(inventory);

  return {
    inventory,
    fishing,
    catalog: ALL_ITEMS
  };
}

// ================= CATALOG VALIDATION =================

export function validateCatalog(): void {
  const ids = new Set(
    ALL_ITEMS.map(item => item.id)
  );

  if (ids.size !== ALL_ITEMS.length) {
    throw new Error("Duplicate item IDs");
  }

  if (WEAPONS.length !== 120) {
    throw new Error("Incorrect weapon count");
  }

  if (ARMOR.length !== 60) {
    throw new Error("Incorrect armor count");
  }

  if (RINGS.length !== 60) {
    throw new Error("Incorrect ring count");
  }

  if (ALL_ITEMS.length !== 275) {
    throw new Error("Incorrect total item count");
  }
}

validateCatalog();

/* =====================================================
   CLAUDE INTEGRATION NOTES

   1. Connect this module to the existing InputManager
      and CombatController.

   2. Use inventory.getTotalStats() for equipment bonuses.

   3. Connect fishing.cast() to the interact action
      when the game detects a valid fishing location.

   4. Call fishing.update() in the game update loop.

   5. Use fishing.reel() when the interact action
      is pressed during a fishing bite.

   6. Connect dungeon rewards to generateDungeonLoot().

   7. Add inventory, shop and equipment interfaces.

   8. Add persistent save/load functionality.

   9. Characters, maps, models and animations are
      handled separately by Claude.

   Initial item names, stats and economy values are
   provisional and require gameplay balancing.

   This module has not been compiled or deployed.
   ===================================================== */
