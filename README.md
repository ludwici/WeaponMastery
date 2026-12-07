<p>By killing creatures you will improve your weapon mastery using a specific weapon. Each weapon has its own mastery scale from 1 to 500. The higher the mastery, the better bonuses will be and the more difficult it will be to improve your mastery.</p>

<p><img src="https://i.postimg.cc/wTxqT3TK/Screenshot-2026-01-20-023905.jpg" alt="image.png"></p>

<p><a href="https://www.curseforge.com/linkout?remoteUrl=https%253a%252f%252frealisticnode.com%252fludwici"><img src="https://i.postimg.cc/P5BJTkQ6/LUDWICI.png" alt="realisticnode"></a></p>

<p>50/500 - Increase damage by 15%<br>
100/500 - Increase signature energy for each hit by 0.2<br>
150/500 - Increase damage by 20%<br>
200/500 - Increase signature energy for each hit by 0.4<br>
250/500 - Increase damage by 30%<br>
300/500 - Increase signature energy for each hit by 0.5<br>
400/500 - Increase damage by 50%<br>
500/500 - Increase signature energy for each hit by 0.8</p>

<p><img src="https://api.hstats.dev/api/embed/17de200b-0791-4fc0-a8b3-0b31a2dd1d13/card.svg?theme=dark&amp;layout=compact&amp;size=md&amp;dark=false" alt="stats"></p>

<hr>

<p>Note: Mastery changes when direct damage is inflicted. Example: A fireball hits a mob and the mob dies. If the fireball creates an explosion that inflicts a burning effect on the mob and the mob dies as a result, mastery will not increase. The effect does not store information about which player applied it, so at the moment I cannot track this without additional mechanics.</p>

<p>Use command <code>/wm</code> to open weapon mastery menu, or <code>/wm_change &lt;player_name&gt; &lt;weapon_id&gt; &lt;new_progress&gt;</code> to change mastery progress (only for op).<br>
Use <code>/wm_change ludwici current 10</code> to improve ludwici mastery in the weapon he holds in his hand by 10 The <code>/wm_reset_all &lt;player&gt; --confirm</code> command can be used to reset all of a player's masteries.</p>

<p>Unknown items do not display in mastery menu. If you have disabled a plugin (or pack) that contained a weapon whose mastery you have already mastered, that weapon will not be displayed in the list. However, this data is still stored in memory. If you enable the plugin again, the mastery will return.</p>

<p>If you are sure you do not want the data to continue to be stored, use the <code>/wm_clean</code> command to delete data about all unknown weapons.</p>

<hr>

<p>Configurable options (in <code>Hytale/UserData/Saves/&lt;YourSave&gt;/mods/ludwici_Weapon Mastery/WeaponMastery.json</code>):<br>
<code>ShowImproveMasteryNotification</code> - for enable/disable notifications<br>
<code>MasteryRate</code> - determines the amount of mastery points you receive for kills<br>
<code>MasteryMode</code> - <code>&quot;KILL&quot;</code> (default value) means that the mastery will improve due to killing mobs. <code>&quot;DAMAGE&quot;</code> means that the mastery will improve with each hit (like old World of Warcraft system)<br>
<code>MasteryChance</code> - With each mastery level, the chance to improve the mastery increases. You can change this parameter to increase or decrease this chance. Valid values ​​are from 0.1 to 0.9 (to make the chance occur less frequently) or from 1.1 to 2.0 (to make the chance occur more frequently).<br>
<code>IgnoredWeapons</code> - If you don't want to improve your skill with certain weapons, you can specify their IDs in the config. Example:</p>

<pre><code>&quot;IgnoredWeapons&quot;: [&#10;    &quot;Weapon_Longsword_Flame&quot;&#10;]</code></pre>

<p><code>IgnoredRoles</code> - If you don't want to improve your mastery with certain entity roles, you can specify their names in the config. Example:</p>

<pre><code>&quot;IgnoredRoles&quot;: [&#10;    &quot;Boar&quot;&#10;]</code></pre>

<p><a href="https://www.patreon.com/ludwici"><img src="https://cdn.jsdelivr.net/npm/@intergrav/devins-badges@3/assets/cozy/donate/patreon-singular_64h.png" alt="patreon-singular"></a> <a href="https://www.curseforge.com/linkout?remoteUrl=https%253a%252f%252fko-fi.com%252fludwici"><img src="https://cdn.jsdelivr.net/npm/@intergrav/devins-badges@3/assets/cozy/donate/kofi-singular-alt_64h.png" alt="kofi-singular"></a></p>

<p>My modpacks:<br>
<a href="https://www.curseforge.com/minecraft/modpacks/cobblewatch"><img src="https://i.postimg.cc/kg0VTRKw/Untitled-125.jpg" alt="cobblewatch"></a></p>

<p>Check my other mods:</p>

<p><a href="https://www.curseforge.com/minecraft/mc-mods/carpet-variants"><img src="https://i.imgur.com/G1XpmL4.png" alt="carpet-variants"></a> <a href="https://www.curseforge.com/minecraft/mc-mods/copper-deco"><img src="https://i.postimg.cc/8c2kJqYK/copperdeco125.png" alt="copper-deco"></a> <a href="https://www.curseforge.com/minecraft/mc-mods/mob-loot-variants"><img src="https://i.imgur.com/n1X16BM.png" alt="mob-loot-variants"></a> <a href="https://www.curseforge.com/minecraft/mc-mods/better-block-sounds-fork"><img src="https://i.imgur.com/epM9STT.png" alt="better-block-sounds-fork"></a> <a href="https://www.curseforge.com/minecraft/mc-mods/slime-overhaul"><img src="https://i.postimg.cc/7LPXcWkr/so-logo-mini.png" alt="slime-overhaul"></a> <a href="https://www.curseforge.com/minecraft/mc-mods/polyglot"><img src="https://i.postimg.cc/d3RCh0RZ/polyglot-mini.jpg" alt="polyglot"></a> <a href="https://www.curseforge.com/hytale/mods/weapon-mastery"><img src="https://i.postimg.cc/C1fM4HHC/WM125.jpg" alt="weapon-mastery"></a> <a href="https://www.curseforge.com/minecraft/mc-mods/big-water"><img src="https://i.postimg.cc/NMB0gG5S/icon.png" alt="bigwater"></a> <a href="https://www.curseforge.com/minecraft/mc-mods/tooltipfix-modern"><img src="https://i.postimg.cc/6qSwj7h9/637375641204961499.jpg" alt="tooltipfixmodern"></a> <a href="https://www.curseforge.com/minecraft/mc-mods/geotagged-screenshots-modern"><img src="https://i.postimg.cc/Hk1LqTBC/638380104633127064-125.png" alt="geotagged-screenshots-modern"></a> <a href="https://www.curseforge.com/minecraft/mc-mods/ad-astra-emi-compat"><img src="https://i.postimg.cc/RFhC7hVf/Ad-Astra-EMI-Compat-logo-125.png" alt="ad-astra-emi-compat"></a> <a href="https://www.curseforge.com/minecraft/mc-mods/cobblemon-raid-den-icons"><img src="https://i.postimg.cc/fywpGqft/cri.png" alt="cobblemon-raid-den-icons"></a> <a href="https://www.curseforge.com/minecraft/mc-mods/cobblemon-pokedex-network"><img src="https://i.postimg.cc/pLhfzVGZ/cpn.png" alt="cobblemon-pokedex-network"></a> <a href="https://www.curseforge.com/minecraft/mc-mods/cobblemon-streamer-mode"><img src="https://i.postimg.cc/8zX55R0Q/csm.png" alt="cobblemon-streamer-mode"></a></p>
