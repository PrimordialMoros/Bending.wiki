In `bending.conf` you can toggle which protection plugins you want bending to respect.

<details><summary>Default Config</summary>

```hocon
protection {
    GriefPrevention=true
    LWC=true
    Towny=true
    WorldGuard=true
}
```
</details>

### Towny

Players can only use bending inside towns if they are allowed to build in them.

### WorldGuard

A custom `bending` state flag is registered that you can set to allow or deny bending inside a region.

For example, `/rg flag arena bending allow` will allow players to bend inside a region named "arena".