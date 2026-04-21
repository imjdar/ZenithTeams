# ZenithTeams ⚔️

**An Advanced, High-Performance Team Management Framework for Minecraft (Paper/Spigot 1.21.1)**

![Java](https://img.shields.io/badge/Java-21-orange?style=flat-square&logo=java)
![PaperMC](https://img.shields.io/badge/API-PaperMC_1.21.1-blue?style=flat-square)
![Jackson](https://img.shields.io/badge/JSON-Jackson_Databind-lightgrey?style=flat-square)
![Author](https://img.shields.io/badge/Author-JDAR-success?style=flat-square)

ZenithTeams is a lightweight, robust, and highly optimized team management plugin designed for modern Minecraft servers. Built with a strong focus on **User Experience (UX)** and **Performance (O(1) memory caching)**, it completely revamps how players interact, group up, and collaborate in-game.

## ✨ Core Features

* **Flicker-Free UI Ecosystem:** Seamless integration with Bukkit's Scoreboard API. Features a minimalist sidebar, dynamic TabList prefixes, and synchronized native player glowing based on the team's designated color.
* **Asynchronous Data Persistence:** Utilizes `Jackson` for lightning-fast JSON serialization. Data reads/writes are handled asynchronously to ensure zero server lag (TPS drops).
* **Team Vault (Shared Inventory):** A safe, cross-session shared chest for team members. Items are mathematically serialized to `Base64` strings for secure JSON storage.
* **Vectorial Compass Tracking:** A real-time, asynchronous action-bar tracker that calculates the yaw and distance of the nearest teammate, displaying dynamic directional arrows (↑, ↗, →, etc.).
* **Smart Interactions & Chat:**
    * Interactive chat buttons for invites (`[ACCEPT]` / `[DENY]`).
    * Isolated Private Team Chat toggle.
    * Complete Friendly Fire (PvP) protection among members.
* **Intelligent Leadership Succession:** If a leader leaves, the system automatically delegates leadership to the next oldest member. If the team is empty, it securely purges all data to prevent memory leaks.

## ⌨️ Commands

The primary command is `/team` (Aliases: `/teams`, `/zt`).

| Command | Description | Permission/Role |
| :--- | :--- | :--- |
| `/team create <id> <Name> <Color>` | Creates a new team with a specific color. | Anyone |
| `/team invite <Player>` | Sends an interactive invite to a player. | Leader Only |
| `/team join <id>` | Sends a join request to a team's leader. | Anyone |
| `/team accept/deny <Player/ID>` | Context-aware command to accept requests or invites. | Anyone |
| `/team chat` (or `/team c`) | Toggles private team chat mode. | Member |
| `/team sethome` | Sets the team's base at your current location. | Leader Only |
| `/team home` | Teleports you to the team's base. | Member |
| `/team chest` (or `/team vault`) | Opens the shared Base64 serialized team vault. | Member |
| `/team kick <Player>` | Removes a member from the team. | Leader Only |
| `/team leave` | Leaves your current team. | Member |
| `/team disband` | Permanently deletes the team and its data. | Leader Only |

## 🛠️ Technical Architecture

This project strictly follows best practices for Spigot plugin development:
1.  **Separation of Concerns:** Distinct layers for Models (`ZenithTeam`), Logic (`TeamManager`), Persistence (`TeamDataStorage`), and UI (`ScoreboardEngine`).
2.  **Memory Leak Prevention:** Active cleanup on `PlayerQuitEvent` and robust cache invalidation.
3.  **Modern Adventure API:** Uses Kyori's Adventure API for legacy-free, component-based text rendering.

## 🚀 Installation & Setup

1. Requires a server running **PaperMC 1.21.1** (or a compatible fork) and **Java 21**.
2. Download the latest `.jar` from the releases page.
3. Drop the `.jar` into your server's `plugins/` folder.
4. Restart the server. The plugin will automatically generate the `plugins/ZenithTeams/teams` and `plugins/ZenithTeams/players` data folders.

---
*Developed by JDAR as part of an advanced Minecraft Software Architecture portfolio.*
