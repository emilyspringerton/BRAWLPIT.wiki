![Image](https://ssb.wiki.gallery/images/thumb/f/fe/MeleeLightShield.png/250px-MeleeLightShield.png)

![Image](https://ssb.wiki.gallery/images/thumb/f/fb/Jigglypuff_Shield_Break.gif/200px-Jigglypuff_Shield_Break.gif)

![Image](https://media.eventhubs.com/images/2020/07/3-heres-recommended-list-out-shield-options-entire-super-smash-bro.jpg)

Below is a **clear, testable acceptance-criteria spec** for **shield behavior** in **Super Smash Bros. Melee**, written as if you were implementing or validating a faithful clone.

---

# ✅ Acceptance Criteria: Shields (SSBM)

## 1. Shield Activation & State

### 1.1 Input

* **Given** the player presses and holds a shield input (L or R trigger)
* **When** the character is in a neutral, actionable state
* **Then** a shield state is entered within **1 frame**

### 1.2 Shield Bubble Creation

* **Then** a spherical shield bubble appears:

  * Centered slightly above the character’s origin
  * Scaled to a **character-specific base radius**
  * Rendered semi-transparent with team color tint

### 1.3 Analog Shield Strength

* **Given** analog trigger input
* **Then** shield size scales linearly with trigger depression
* **And** partial shields consume shield health more slowly

---

## 2. Shield Health (Durability)

### 2.1 Initial Values

* **Given** a fresh shield
* **Then** shield health starts at **60 units**

### 2.2 Passive Drain

* **While** shield is held
* **Then** shield health drains at **~0.28 units per frame**

### 2.3 Regeneration

* **When** shield is released
* **Then** shield health regenerates at **~0.17 units per frame**
* **And** regeneration only occurs while **not shielding**

---

## 3. Shield Size & Visual Feedback

### 3.1 Shrinking

* **Given** shield health decreases
* **Then** shield bubble radius shrinks proportionally

### 3.2 Critical Shield

* **When** shield health < ~10 units
* **Then** shield visually flickers and becomes very small

### 3.3 Shield Break Warning

* **Then** audio/visual cues intensify as break threshold approaches

---

## 4. Shield Damage & Interaction

### 4.1 Damage Conversion

* **Given** an attack hits the shield
* **Then** damage is converted to shield damage using:

  * Attack damage
  * Shield damage multipliers
  * Freshness (stale-move negation)

### 4.2 Shield Stun

* **Then** defender enters shield stun:

  * Duration scales with damage
  * Defender cannot act until stun ends

### 4.3 Pushback

* **Then** both attacker and defender experience pushback
* **And** pushback scales with:

  * Damage
  * Attacker velocity
  * Shield angle

---

## 5. Shield Angling

### 5.1 Input

* **Given** player tilts control stick while shielding
* **Then** shield bubble offsets toward stick direction

### 5.2 Coverage

* **Then** shield angling increases coverage on one side
* **And** exposes the opposite side proportionally

### 5.3 Hit Resolution

* **Then** hit detection uses the **offset shield position**
* **And** attacks may bypass shield if poorly angled

---

## 6. Shield Drop & Actions

### 6.1 Shield Release

* **When** shield input is released
* **Then** character exits shield after **11 frames** (shield drop lag)

### 6.2 Immediate Actions

* **Then** the following are allowed during shield:

  * Jump (jump-cancel shield)
  * Grab (shield grab)
  * Roll / Spot Dodge
  * Up-B (out of shield)

---

## 7. Shield Break

### 7.1 Break Condition

* **When** shield health reaches **0**
* **Then** shield shatters instantly

### 7.2 Shield Break State

* **Then** defender:

  * Enters stunned animation
  * Cannot act
  * Is vulnerable to all attacks

### 7.3 Duration

* **Then** shield break stun lasts **~300 frames**
* **And** duration scales slightly with remaining shield health overflow

---

## 8. Edge Cases & Accuracy Requirements

### 8.1 Light Shielding

* **Given** partial trigger press
* **Then** shield:

  * Is larger
  * Pushes opponents further away
  * Takes less shield damage per hit

### 8.2 Multi-Hit Attacks

* **Then** each hit applies shield damage and stun independently

### 8.3 Projectile Interaction

* **Then** projectiles:

  * Deal shield damage
  * Do not cause hitlag on attacker
  * Respect shield angling

---

## 9. Fidelity Constraints (Must-Match Melee)

* Frame timing must match **60 FPS deterministic logic**
* Shield sizes must be **character-specific**
* Shield stun must feel **sticky and punitive**
* Shield pressure must enable:

  * Shield pokes
  * Shield breaks
  * Frame-tight out-of-shield punishes

---

## 10. Pass / Fail Summary

**This system passes acceptance if:**

* Players can reliably shield pressure, poke, and break as in Melee
* Shield angling meaningfully affects outcomes
* Shield break setups behave identically to tournament Melee
* High-level techniques (multishine pressure, drill → grab, jab reset breaks) are possible

---

If you want, I can:

* Convert this into **engine-level pseudocode**
* Write **unit tests / frame tests**
* Or produce a **“what Ultimate changed vs Melee” diff**
