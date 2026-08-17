# Combat System Design Document

## Overview
The combat system is the core gameplay mechanic of Demon Slayer Game Engine. It features real-time action combat with combo systems, breathing techniques, and special attacks.

## Core Components

### 1. Combat System
**Location:** `src/gameplay/combat.h/cpp`

```cpp
class Combat {
public:
    void startCombat(Character* player, Character* enemy);
    void endCombat();
    void processAttack(const Attack& attack);
    void processDefense();
};
```

### 2. Attack System
**Types:**
- Basic Attacks: Light, Medium, Heavy
- Breathing Techniques: Unique abilities specific to character training
- Special Abilities: Character-specific unique techniques
- Ultimate Abilities: Powerful finishers with cooldowns

**Attack Structure:**
```cpp
struct Attack {
    std::string name;
    float damage;
    float knockback;
    float stamina_cost;
    float cooldown;
    AttackType type;
    std::vector<DamageFrame> damage_frames;  // When damage occurs in animation
    HitBox hit_box;
    StatusEffect effect;  // Bleed, stun, burn, etc.
};
```

### 3. Combo System
**Features:**
- Combo chains based on attack sequences
- Damage multipliers for successful combos
- Combo scaling with combo counter
- Combo reset on hit/miss timing

**Combo Mechanics:**
```cpp
struct Combo {
    std::vector<AttackType> sequence;
    float damage_multiplier;  // Per consecutive hit
    int max_hits;
    float reset_time;  // Time before combo resets
};
```

### 4. Breathing Techniques
**Implementation:**
- Water Breathing (defensive, flow-based)
- Wind Breathing (fast, aggressive)
- Stone Breathing (powerful, tanky)
- Flame Breathing (balanced, DoT focus)
- Thunder Breathing (speed-focused)
- More to be added...

**Properties:**
- Unique attack patterns
- Special movement abilities
- Passive bonuses (speed, defense, etc.)
- Stamina efficiency variations

### 5. Damage Calculation

```
Final Damage = Base Damage 
             × Character ATK Multiplier
             × Breathing Technique Multiplier
             × Combo Multiplier
             × (1 - Target DEF%)
             × (1 - Resistance%)
             × Status Effect Multiplier
             × Critical Hit Multiplier (if crit)
```

### 6. Hit Detection
**Methods:**
- Collision-based: Physical collision volumes
- Frame-based: Specific damage frames in animation
- Raycast-based: Direction-specific hits

**Hit Parameters:**
```cpp
struct HitInfo {
    Character* attacker;
    Character* defender;
    float damage;
    glm::vec3 hit_position;
    glm::vec3 knockback_direction;
    bool is_critical;
    StatusEffect status_effect;
};
```

## Status Effects

### Available Effects
- **Bleed** — Continuous damage over time
- **Stun** — Temporary inability to act
- **Knockback** — Force character away
- **Burn** — Fire damage and visual effect
- **Freeze** — Reduced movement speed
- **Poison** — Damage plus stat reduction

### Effect Application
```cpp
class StatusEffect {
public:
    void apply(Character* target);
    void update(float delta_time);
    void expire();
    
    float duration;
    float damage_per_tick;
    float tick_interval;
};
```

## Defense Mechanics

### Block/Parry
- Reduces incoming damage by percentage
- Has stamina cost
- Can lead to counter-attacks
- Partial blocks vs full blocks

### Dodge/Evade
- Invulnerability frames during dodge
- Stamina cost
- Animation-based timing
- Direction-specific dodges

### Passive Defense
- Armor/equipment defense
- Character base defense stat
- Evasion rating (miss chance)

## Stamina System

**Usage:**
- Each attack costs stamina
- Dodging costs stamina
- Blocking costs stamina
- Sprinting costs stamina

**Recovery:**
- Base regeneration over time
- Faster regeneration when idle
- Character stat modifiers

```cpp
const float BASE_STAMINA = 100.0f;
const float REGEN_RATE = 25.0f;  // per second
const float STAMINA_REGEN_DELAY = 0.5f;  // seconds before regeneration starts
```

## Cooldowns and Limiting

### Attack Cooldowns
- Each attack has individual cooldown
- Global cooldown between some attacks
- Cooldown reduction via equipment/abilities

### Ability Cooldowns
- Special abilities have longer cooldowns
- Can be reduced by stats or items
- Visual feedback in UI

## Animation Integration

### Attack Animation States
```cpp
enum class AttackPhase {
    Startup,      // Before damage can occur
    Active,       // Active frames where damage occurs
    Recovery,     // Ending frames of attack
    Complete      // Ready for next action
};
```

### Animation Timing
- Damage frames tied to animation events
- Movement locked during certain frames
- Animation canceling via inputs

## AI Combat Behavior

### Decision Making
- Behavior tree-based decisions
- Pattern recognition of player
- Dynamic strategy adjustment
- Difficulty scaling

### Enemy Attack Patterns
- Predetermined combos
- Random variation within patterns
- Response patterns to player actions
- Healing/buffing routines

## Balance Considerations

### Damage Scaling
- Early game: ~10-20 damage per hit
- Mid game: ~50-100 damage per hit
- Late game: ~200-500 damage per hit
- Boss encounters: Custom scaling

### Combo Bonuses
- Base: 1.0x multiplier
- Per hit: +0.1x multiplier
- Maximum: 2.5-3.0x multiplier

### Stamina Scaling
- Attack cost: 5-15 stamina
- Dodge cost: 20 stamina
- Block cost: 0-10 per hit blocked
- Recovery: 20-30 stamina per second

## Future Enhancements

- [ ] Parry/riposte system
- [ ] Stance changes during combat
- [ ] Environmental hazards affecting combat
- [ ] Multiplayer combat mechanics
- [ ] Advanced combo system with timing windows
- [ ] Weapon-specific combat styles

---

For implementation details, see `src/gameplay/combat.cpp`
