Once your crucible is built, it's time to start melting, alloying, and processing materials. This guide covers all aspects of crucible operation.

## Getting Started

### Initial Setup

1. **Add Fuel**: Place fuel in Crucible Burners or fill Crucible Tanks with lava
2. **Add Materials**: Throw items into the crucible controller or into the top of the crucible
3. **Watch the Smelting**: Watch the items smelt down
4. **Pour the fluids**: Pout out your molten goodies into casts

![Crucible Interface](https://i.imgur.com/Ee5RPJ9.png)  
*Crucible controller interface showing heat level and fluid contents*

### Heat System

Each recipe requires a specific heat level to process.
Any additional heat above that will increase the speed of smelting.

### Byproducts

Some smelting recipes produce byproducts:
- These replace the input item in the crucible
- They can be extracted via the controller using any piping system or hoppers

## Alloying System

### What is Alloying?

Alloying combines different fluids, such as molten metals, to create new materials. This happens automatically when compatible fluids are present in the crucible at sufficient heat.

## Entity Melting

### Overview

Entities (mobs, animals, players) that fall into the crucible will take small amounts of damage over time.
Some entities are able to produce resources when they take damage this way.
For example (by default) an Iron Golem will produce a nugget of iron each time it takes damage in the crucible.

**Requirements:**
- Entity must be inside the crucdible
- Sufficient heat for the entity type
- Some recipes require existing fluid in the crucible

## Fluid Management

### Extracting Fluids

**Methods to remove fluids:**
1. **Crucible Drains**: Connect pipes or fluid containers
2. **Crucible Faucets**: Automatically pour into containers below
3. **Buckets**: Manually extract from the drain with empty buckets