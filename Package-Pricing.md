This section is dedicated to any server owners that wish to balance out EZ radio usage.

Below is an example of how this is executed via Lua.

Everything below should be put into your garrysmod/lua/autorun folder, as it is *shared* code.
***

```lua
--The price table.
local Prices = { ["steel"] = 200, ["aluminum"] = 250, ["explosives"] = 500, ["mini bounding mines"] = 600, ["satchel charges"] = 800,
    ["first-aid kits"] = 50, ["fuel"] = 300, ["tnt"] = 330, ["impact grenades"] = 420, ["coolant"] = 550, ["toolboxes"] = 400,
    ["building tools"] = 3830, ["storage crate"] = 10, ["fumigators"] = 500, ["thermal goggles"] = 780, ["supply radio"] = 460,
    ["tear gas grenades"] = 300, ["mini claymores"] = 360, ["sleeping bag"] = 100, ["advanced parts"] = 1620, ["gas grenades"] = 360,
    ["bioweapon canister"] = 50000, ["stick grenades"] = 470, ["medical supplies"] = 900, ["flashbangs"] = 240, ["fougasse mines"] = 680,
    ["powder kegs"] = 1760, ["titanium"] = 300, ["antimatter"] = 6250000, ["fissile material"] = 5000000, ["farming tools"] = 60, ["gas"] = 500, 
    ["munitions"] = 850, ["light arms"] = 500, ["medium arms"] = 1000, ["heavy arms"] = 1500, ["fabricator weapon"] = 2000, ["frag grenades"] = 500, ["ceramic"] = 2500, ["sentry"] = 1340, ["powerbank"] = 610, ["solar panel"] = 2770,
    ["fluid bottler"] = 710, ["workbench"] = 1740, ["fabricator"] = 6000, ["groundscanner"] = 500, ["crossbow"] = 420, ["glass"] = 50, ["rubber"] = 100,
 	["slams"] = 500, ["cloth"] = 500, ["basic parts"] = 2000, ["oil"] = 375, ["nutrients"] = 120, ["landmines"] = 700, ["plastic"] = 150,
    ["seed kit"] = 10, ["paper"] = 350, ["water"] = 5, ["precision parts"] = 800, ["gold"] = 500, ["lead"] = 200,  ["propellant"] = 400, ["armor"] = 440,
    ["diamond"] = 1000, ["platinum"] = 2000, ["tungsten"] = 150, ["ammo"] = 800, ["smoke grenades"] = 1040, ["rations"] = 300, 
    ["advanced textiles"] = 130, ["incendiary grenades"] = 2100, ["resource crate"] = 10, ["night vision goggles"] = 1560, ["coal"] = 100,
    ["black powder weaponry"] = 220, ["batteries"] = 125, ["timebombs"] = 540, ["headsets"] = 800, ["sticky bomb"] = 420, ["medkits"] = 600,
    ["flares"] = 300, ["glowsticks"] = 200, ["detpacks"] = 400, ["dynamite"] = 360, ["mini grenades"] = 600, ["uranium"] = 65000, ["silver"] = 750, ["copper"] = 300, ["wood"] = 50, ["organics"] = 125, ["fuel"] = 120, ["chemicals"] = 500, ["concrete"] = 1000, ["rubber"] = 250, ["buggy"] = 2350, ["airboat"] = 1980, ["willy jeep"] = 2480, ["kuebelwagen"] = 2180, ["willy jeep m1919"] = 3540, ["kuebelwagen mg34"] = 3200
}
--The code below checks if the price is greater than your JBux balance.
hook.Add("JMod_CanRadioRequest", "JBuxBalanceCheck", function(ply, transceiver, pkg)
    local bal = JSMod.JBuxList[ply:SteamID()] or 0
    local price = Prices[pkg] or 0
    if not bal then JSMod.JBuxListInfo(ply) end
    if (price > bal) then
         return false, "You cannot afford this package yet! You need "..Prices[pkg] - bal.." more JBux!" 
    end
end)
--If the above returns true(i.e. not false), then the hook below deducts the balance from your JBux wallet.
hook.Add("JMod_RadioDelivery", "JBuxBalanceDeduct", function(ply, transceiver, pkg, time, pos)
    if JSMod.JBuxList[ply:SteamID()] and Prices[pkg] then GAMEMODE:SetJBux(ply, (JSMod.JBuxList[ply:SteamID()] - Prices[pkg]), false) end
end)```