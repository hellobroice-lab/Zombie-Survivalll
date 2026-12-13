import pygame
import random
import math
import sys
import json
import os

pygame.init()

W, H = 960, 540
screen = pygame.display.set_mode((0, 0), pygame.FULLSCREEN)
SW, SH = screen.get_size()
portrait = SH > SW
game = pygame.Surface((W, H))
clock = pygame.time.Clock()

font = pygame.font.Font(None, 28)
big = pygame.font.Font(None, 65)
small = pygame.font.Font(None, 20)

WHITE = (245, 245, 245)
GREEN = (45, 220, 100)
RED = (220, 55, 55)
YELLOW = (255, 210, 40)
DARK = (20, 26, 30)

state = "menu"
money = 0
damage_level = 0
speed_level = 0
health_level = 0

weapon_shop = [
    {"name": "Пистолет", "price": 0},
    {"name": "Револьвер", "price": 60},
    {"name": "SMG", "price": 120},
    {"name": "Дробовик", "price": 180},
    {"name": "Автомат", "price": 250},
    {"name": "Снайперка", "price": 350},
    {"name": "Лазер", "price": 500},
    {"name": "Миниган", "price": 650}
]

owned_weapons = [0]
selected_weapon = 0

skin_shop = [
    {"name": "Солдат", "price": 0, "body": (30, 95, 185), "legs": (35, 45, 75)},
    {"name": "Красный боец", "price": 100, "body": (200, 45, 45), "legs": (100, 25, 25)},
    {"name": "Ниндзя", "price": 200, "body": (35, 35, 40), "legs": (15, 15, 20)},
    {"name": "Медик", "price": 300, "body": (40, 175, 105), "legs": (25, 85, 60)},
    {"name": "Золотой", "price": 500, "body": (225, 175, 30), "legs": (125, 85, 20)},
    {"name": "Киборг", "price": 700, "body": (45, 185, 205), "legs": (30, 65, 90)},
    {"name": "Жанель", "price": 800, "body": (235, 105, 175), "legs": (145, 55, 120)}
]

owned_skins = [0]
selected_skin = 0

map_shop = [
    {"name": "Заброшенный город", "price": 0},
    {"name": "Пустыня", "price": 500}
]

owned_maps = [0]
selected_map = 0

SAVE_FILE = os.path.join(
    os.path.dirname(os.path.abspath(__file__)),
    "zombie_save.json"
)


def save_progress():
    data = {
        "money": money,
        "damage_level": damage_level,
        "speed_level": speed_level,
        "health_level": health_level,
        "owned_weapons": owned_weapons,
        "selected_weapon": selected_weapon,
        "owned_skins": owned_skins,
        "selected_skin": selected_skin,
        "owned_maps": owned_maps,
        "selected_map": selected_map
    }

    try:
        temp_file = SAVE_FILE + ".tmp"
        with open(temp_file, "w", encoding="utf-8") as f:
            json.dump(data, f)
        os.replace(temp_file, SAVE_FILE)
    except Exception as e:
        print("Ошибка сохранения:", e)


def load_progress():
    global money, damage_level, speed_level, health_level
    global owned_weapons, selected_weapon
    global owned_skins, selected_skin
    global owned_maps, selected_map

    try:
        with open(SAVE_FILE, "r", encoding="utf-8") as f:
            data = json.load(f)

        money = max(0, int(data.get("money", 0)))
        damage_level = max(0, int(data.get("damage_level", 0)))
        speed_level = max(0, int(data.get("speed_level", 0)))
        health_level = max(0, int(data.get("health_level", 0)))

        owned_weapons = [
            i for i in data.get("owned_weapons", [0])
            if isinstance(i, int) and 0 <= i < len(weapon_shop)
        ]

        owned_skins = [
            i for i in data.get("owned_skins", [0])
            if isinstance(i, int) and 0 <= i < len(skin_shop)
        ]

        owned_maps = [
            i for i in data.get("owned_maps", [0])
            if isinstance(i, int) and 0 <= i < len(map_shop)
        ]

        for collection in (owned_weapons, owned_skins, owned_maps):
            if 0 not in collection:
                collection.append(0)

        selected_weapon = data.get("selected_weapon", 0)
        selected_skin = data.get("selected_skin", 0)
        selected_map = data.get("selected_map", 0)

        if selected_weapon not in owned_weapons:
            selected_weapon = 0
        if selected_skin not in owned_skins:
            selected_skin = 0
        if selected_map not in owned_maps:
            selected_map = 0

        print("Прогресс загружен!")

    except FileNotFoundError:
        print("Начата новая игра!")
    except Exception as e:
        print("Ошибка загрузки:", e)


load_progress()


def get_max_health():
    hp = 100 + health_level * 20

    if selected_skin == 6:
        hp *= 1.10

    return hp


player = [480.0, 270.0, 100.0]
zombies = []
bullets = []
coins = []
bosses = []

round_num = 1
spawned = 0
kills = 0
spawn_timer = 0
shoot_timer = 0
boss_started = False

touches = {}
joy_id = None
fire_ids = set()
mouse_joy = False
mouse_fire = False
joy_start = (145, H-135)

buildings = [
    pygame.Rect(25, 30, 145, 115),
    pygame.Rect(235, 25, 125, 100),
    pygame.Rect(590, 25, 150, 105),
    pygame.Rect(800, 30, 135, 115),
    pygame.Rect(25, 405, 145, 105),
    pygame.Rect(250, 420, 130, 90),
    pygame.Rect(600, 415, 140, 95),
    pygame.Rect(800, 405, 135, 105)
]

trees = [
    (205, 180), (420, 80), (760, 250),
    (180, 350), (460, 450), (780, 360),
    (900, 230), (350, 300)
]

crates = [
    (300, 180), (650, 350), (520, 120),
    (110, 280), (850, 300)
]

desert_ruins = [
    pygame.Rect(35, 35, 135, 85),
    pygame.Rect(780, 35, 140, 90),
    pygame.Rect(35, 420, 145, 75),
    pygame.Rect(780, 415, 140, 80),
    pygame.Rect(390, 30, 95, 60),
    pygame.Rect(440, 445, 110, 55)
]

cacti = [
    (240, 100), (330, 390), (700, 180),
    (850, 260), (180, 300), (570, 390),
    (650, 80), (300, 260)
]

rocks = [
    (300, 160), (600, 330), (500, 100),
    (120, 350), (850, 350), (750, 450)
]

obstacles = []


def rebuild_obstacles():
    global obstacles
    obstacles = []

    if selected_map == 0:
        obstacles.extend(buildings)

        for x, y in trees:
            obstacles.append(pygame.Rect(x-17, y-17, 34, 34))

        for x, y in crates:
            obstacles.append(pygame.Rect(x, y, 30, 30))
    else:
        obstacles.extend(desert_ruins)

        for x, y in cacti:
            obstacles.append(pygame.Rect(x-12, y-18, 24, 36))

        for x, y in rocks:
            obstacles.append(pygame.Rect(x-16, y-12, 32, 24))


rebuild_obstacles()


def get_position(pos):
    x, y = pos

    if portrait:
        return int(y / SH * W), int((1 - x / SW) * H)

    return int(x / SW * W), int(y / SH * H)


def draw_text(txt, x, y, f=font, color=WHITE):
    img = f.render(str(txt), True, color)
    game.blit(img, (x, y))


def button(txt, rect, color=(35, 100, 70)):
    rect = pygame.Rect(rect)
    pygame.draw.rect(game, color, rect, border_radius=12)
    pygame.draw.rect(game, GREEN, rect, 3, border_radius=12)

    img = font.render(txt, True, WHITE)
    game.blit(img, img.get_rect(center=rect.center))


def blocked(x, y, radius=13):
    hitbox = pygame.Rect(
        int(x-radius), int(y-radius),
        radius*2, radius*2
    )

    return any(hitbox.colliderect(r) for r in obstacles)


def move_object(obj, dx, dy, radius=13):
    nx = obj[0] + dx
    ny = obj[1] + dy

    if not blocked(nx, obj[1], radius):
        obj[0] = nx

    if not blocked(obj[0], ny, radius):
        obj[1] = ny


def move_boss(boss, dx, dy, speed, dt):
    angle = math.atan2(dy, dx)

    directions = [
        angle,
        angle + 0.45,
        angle - 0.45,
        angle + 0.9,
        angle - 0.9,
        angle + 1.35,
        angle - 1.35,
        angle + 1.8,
        angle - 1.8,
        angle + 2.4,
        angle - 2.4,
        angle + math.pi
    ]

    old_x = boss[0]
    old_y = boss[1]

    for a in directions:
        boss[0] = old_x
        boss[1] = old_y

        step_x = math.cos(a) * speed * dt
        step_y = math.sin(a) * speed * dt

        move_object(boss, step_x, step_y, 25)

        moved = math.hypot(
            boss[0] - old_x,
            boss[1] - old_y
        )

        if moved > 0.1:
            return

    boss[0] = old_x
    boss[1] = old_y


def draw_city():
    game.fill((53, 78, 54))

    for x in range(0, W, 35):
        for y in range(0, H, 35):
            pygame.draw.circle(game, (65, 91, 59), (x+10, y+12), 2)

    pygame.draw.rect(game, (65, 68, 70), (0, 195, W, 150))
    pygame.draw.rect(game, (120, 115, 100), (0, 195, W, 7))
    pygame.draw.rect(game, (120, 115, 100), (0, 338, W, 7))

    for x in range(0, W, 100):
        pygame.draw.rect(game, (190, 175, 125), (x, 267, 55, 5))

    for i, r in enumerate(buildings):
        pygame.draw.rect(game, (35, 39, 43), (r.x+6, r.y+7, r.w, r.h))
        pygame.draw.rect(game, (105, 105, 99), r)
        pygame.draw.rect(game, (65, 68, 70), r, 4)
        pygame.draw.rect(game, (75, 48, 43), (r.x-5, r.y-9, r.w+10, 15))

        for wx in range(r.x+13, r.right-20, 37):
            for wy in range(r.y+20, r.bottom-20, 36):
                pygame.draw.rect(game, (32, 48, 55), (wx, wy, 21, 19))
                pygame.draw.rect(game, (145, 130, 95), (wx, wy, 21, 19), 2)

        pygame.draw.rect(game, (65, 42, 30), (r.centerx-11, r.bottom-30, 22, 30))
        draw_text(str(i+1), r.x+8, r.y+5, small)

    for x, y in trees:
        pygame.draw.ellipse(game, (30, 45, 30), (x-22, y+15, 45, 13))
        pygame.draw.rect(game, (100, 65, 38), (x-6, y-2, 12, 30))
        pygame.draw.circle(game, (25, 75, 37), (x, y-7), 23)
        pygame.draw.circle(game, (42, 115, 52), (x-9, y-14), 14)
        pygame.draw.circle(game, (55, 135, 60), (x+8, y-6), 12)

    for x, y in crates:
        pygame.draw.rect(game, (95, 60, 32), (x, y, 30, 30))
        pygame.draw.rect(game, (170, 120, 65), (x, y, 30, 30), 3)
        pygame.draw.line(game, (65, 42, 25), (x, y), (x+30, y+30), 3)
        pygame.draw.line(game, (65, 42, 25), (x+30, y), (x, y+30), 3)


def draw_desert():
    game.fill((190, 151, 91))

    for x in range(0, W, 35):
        for y in range(0, H, 35):
            pygame.draw.circle(game, (170, 132, 76), (x+10, y+12), 2)

    pygame.draw.rect(game, (135, 103, 66), (0, 195, W, 150))
    pygame.draw.rect(game, (210, 174, 112), (0, 195, W, 7))
    pygame.draw.rect(game, (210, 174, 112), (0, 338, W, 7))

    for x in range(0, W, 100):
        pygame.draw.rect(game, (225, 190, 125), (x, 267, 55, 5))

    for r in desert_ruins:
        pygame.draw.rect(game, (115, 83, 53), (r.x+6, r.y+7, r.w, r.h))
        pygame.draw.rect(game, (170, 128, 77), r)
        pygame.draw.rect(game, (105, 76, 48), r, 4)

        for wx in range(r.x+15, r.right-15, 35):
            pygame.draw.rect(game, (100, 72, 48), (wx, r.y+20, 15, 20))

    for x, y in cacti:
        pygame.draw.ellipse(game, (120, 88, 49), (x-18, y+17, 36, 10))
        pygame.draw.rect(game, (35, 115, 55), (x-7, y-20, 14, 48), border_radius=7)
        pygame.draw.rect(game, (35, 115, 55), (x-18, y-5, 12, 25), border_radius=6)
        pygame.draw.rect(game, (35, 115, 55), (x+6, y-12, 12, 28), border_radius=6)

    for x, y in rocks:
        pygame.draw.ellipse(game, (110, 88, 65), (x-17, y-11, 36, 26))
        pygame.draw.ellipse(game, (150, 120, 83), (x-13, y-12, 27, 18))


def draw_location():
    if selected_map == 0:
        draw_city()
    else:
        draw_desert()


def select_map(i):
    global money, selected_map

    if i in owned_maps:
        selected_map = i
        rebuild_obstacles()
        save_progress()

    elif money >= map_shop[i]["price"]:
        money -= map_shop[i]["price"]
        owned_maps.append(i)
        selected_map = i
        rebuild_obstacles()
        save_progress()


def draw_map_shop():
    game.fill((22, 29, 35))
    draw_text("MAP SELECT", 330, 25, big, GREEN)
    draw_text("YOUR MONEY: $" + str(money), 370, 90, font, YELLOW)

    for i, m in enumerate(map_shop):
        x, y = 150, 160 + i*125
        rect = pygame.Rect(x, y, 660, 95)

        color = (45, 100, 65) if i == selected_map else (45, 55, 65)
        pygame.draw.rect(game, color, rect, border_radius=15)
        pygame.draw.rect(game, GREEN, rect, 3, border_radius=15)

        if i == 0:
            pygame.draw.rect(game, (65, 70, 65), (x+20, y+15, 110, 65))
            pygame.draw.rect(game, (105, 75, 50), (x+30, y+25, 35, 25))
            pygame.draw.circle(game, (35, 110, 45), (x+100, y+35), 17)
        else:
            pygame.draw.rect(game, (190, 150, 80), (x+20, y+15, 110, 65))
            pygame.draw.circle(game, (135, 100, 60), (x+75, y+45), 20)
            pygame.draw.rect(game, (35, 115, 55), (x+100, y+25, 9, 35), border_radius=4)

        draw_text(m["name"], x+155, y+18)

        if i in owned_maps:
            status = "ВЫБРАНА" if i == selected_map else "ВЫБРАТЬ"
            draw_text(status, x+155, y+55, font, GREEN)
        else:
            draw_text("КУПИТЬ: $" + str(m["price"]), x+155, y+55, font, YELLOW)

    button("BACK", pygame.Rect(350, 445, 260, 60))


def select_skin(i):
    global money, selected_skin

    if i in owned_skins:
        selected_skin = i
        save_progress()

    elif money >= skin_shop[i]["price"]:
        money -= skin_shop[i]["price"]
        owned_skins.append(i)
        selected_skin = i
        save_progress()


def draw_skin_shop():
    game.fill((20, 27, 32))
    draw_text("SKIN SHOP", 350, 15, big, GREEN)
    draw_text("YOUR MONEY: $" + str(money), 370, 75, font, YELLOW)

    for i, skin in enumerate(skin_shop):
        col = i % 2
        row = i // 2
        x = 90 + col*410
        y = 115 + row*85
        rect = pygame.Rect(x, y, 350, 75)

        color = (65, 45, 75) if i == selected_skin else (40, 50, 60)
        pygame.draw.rect(game, color, rect, border_radius=10)
        pygame.draw.rect(game, GREEN, rect, 2, border_radius=10)

        cx, cy = x+40, y+42
        pygame.draw.rect(game, skin["legs"], (cx-9, cy+3, 7, 17))
        pygame.draw.rect(game, skin["legs"], (cx+3, cy+3, 7, 17))
        pygame.draw.rect(game, skin["body"], (cx-13, cy-13, 26, 23))
        pygame.draw.circle(game, (235, 185, 145), (cx, cy-20), 10)

        if i == 6:
            pygame.draw.circle(game, (90, 35, 65), (cx, cy-22), 13, 4)
            pygame.draw.rect(game, (90, 35, 65), (cx-13, cy-23, 6, 23))
            pygame.draw.rect(game, (90, 35, 65), (cx+7, cy-23, 6, 23))

        draw_text(skin["name"], x+85, y+12)

        if i == 6:
            draw_text("+50% УРОН | +10% HP", x+85, y+58, small, YELLOW)

        if i in owned_skins:
            status = "SELECTED" if i == selected_skin else "SELECT"
            draw_text(status, x+85, y+43, small, GREEN)
        else:
            draw_text("BUY $" + str(skin["price"]), x+85, y+43, small, YELLOW)

    button("BACK", pygame.Rect(350, 455, 260, 55))


def draw_player(x, y):
    skin = skin_shop[selected_skin]

    pygame.draw.ellipse(game, (25, 35, 30), (x-18, y+13, 36, 11))
    pygame.draw.rect(game, skin["legs"], (x-12, y+4, 10, 17))
    pygame.draw.rect(game, skin["legs"], (x+3, y+4, 10, 17))
    pygame.draw.rect(game, skin["body"], (x-15, y-13, 30, 24), border_radius=6)
    pygame.draw.rect(game, skin["legs"], (x-15, y-13, 30, 24), 2)
    pygame.draw.circle(game, (235, 185, 145), (x, y-22), 12)

    pygame.draw.circle(game, (30, 30, 30), (x-4, y-23), 2)
    pygame.draw.circle(game, (30, 30, 30), (x+4, y-23), 2)

    if selected_skin == 0:
        pygame.draw.rect(game, (40, 55, 35), (x-10, y-34, 20, 6))
    elif selected_skin == 1:
        pygame.draw.rect(game, (120, 20, 20), (x-10, y-34, 20, 6))
    elif selected_skin == 2:
        pygame.draw.rect(game, (15, 15, 20), (x-12, y-25, 24, 7))
    elif selected_skin == 4:
        pygame.draw.circle(game, YELLOW, (x, y-22), 13, 3)
    elif selected_skin == 5:
        pygame.draw.circle(game, (30, 255, 255), (x+5, y-25), 3)
    elif selected_skin == 6:
        pygame.draw.circle(game, (90, 35, 65), (x, y-25), 14)
        pygame.draw.circle(game, (235, 185, 145), (x, y-22), 10)

    pygame.draw.line(game, (220, 175, 135), (x+12, y+2), (x+25, y-2), 7)

    weapon_colors = [
        (45, 45, 50), (100, 100, 105), (35, 40, 45),
        (85, 55, 35), (40, 50, 40), (90, 65, 40),
        (35, 100, 160), (55, 60, 65)
    ]

    pygame.draw.rect(game, weapon_colors[selected_weapon], (x+19, y-8, 32, 9))
    pygame.draw.rect(game, (130, 130, 135), (x+43, y-7, 12, 5))


def draw_zombie(x, y, skin):
    skins = [
        ((80, 160, 75), (45, 95, 45)),
        ((145, 145, 90), (85, 75, 55)),
        ((85, 135, 110), (40, 75, 65)),
        ((160, 95, 70), (95, 50, 40))
    ]

    body, clothes = skins[skin]

    pygame.draw.ellipse(game, (30, 40, 30), (x-15, y+12, 30, 9))
    pygame.draw.rect(game, clothes, (x-11, y+5, 9, 17))
    pygame.draw.rect(game, clothes, (x+3, y+5, 9, 17))
    pygame.draw.rect(game, body, (x-14, y-13, 28, 24), border_radius=5)
    pygame.draw.line(game, body, (x-12, y-8), (x-23, y+3), 7)
    pygame.draw.line(game, body, (x+12, y-8), (x+23, y+3), 7)
    pygame.draw.circle(game, body, (x, y-22), 12)
    pygame.draw.circle(game, RED, (x-5, y-24), 3)
    pygame.draw.circle(game, RED, (x+5, y-24), 3)
    pygame.draw.line(game, (45, 30, 30), (x-5, y-14), (x+5, y-14), 3)


def draw_boss(x, y, hp, max_hp, second=False):
    body_color = (115, 55, 125) if second else (100, 45, 48)
    head_color = (165, 75, 175) if second else (145, 55, 55)

    pygame.draw.ellipse(game, (25, 35, 30), (x-40, y+28, 80, 18))
    pygame.draw.rect(game, body_color, (x-25, y+22, 18, 25))
    pygame.draw.rect(game, body_color, (x+7, y+22, 18, 25))
    pygame.draw.rect(game, body_color, (x-36, y-17, 72, 55), border_radius=13)
    pygame.draw.line(game, body_color, (x-32, y-5), (x-49, y+25), 15)
    pygame.draw.line(game, body_color, (x+32, y-5), (x+49, y+25), 15)
    pygame.draw.circle(game, head_color, (x, y-33), 29)
    pygame.draw.circle(game, YELLOW, (x-11, y-37), 6)
    pygame.draw.circle(game, YELLOW, (x+11, y-37), 6)

    pygame.draw.rect(game, (40, 20, 20), (x-45, y-73, 90, 10))
    pygame.draw.rect(
        game, RED,
        (x-45, y-73, int(90*max(0, hp)/max_hp), 10)
    )


def start_game():
    global player, zombies, bullets, coins, bosses
    global round_num, kills, spawned
    global spawn_timer, shoot_timer, boss_started

    player = [480.0, 270.0, get_max_health()]
    zombies = []
    bullets = []
    coins = []
    bosses = []
    round_num = 1
    kills = 0
    spawned = 0
    spawn_timer = 0
    shoot_timer = 0
    boss_started = False


def spawn_zombie():
    for _ in range(100):
        side = random.randrange(4)

        if side == 0:
            x, y = random.randint(20, W-20), 15
        elif side == 1:
            x, y = random.randint(20, W-20), H-15
        elif side == 2:
            x, y = 15, random.randint(20, H-20)
        else:
            x, y = W-15, random.randint(20, H-20)

        if not blocked(x, y, 16):
            if selected_map == 1:
                hp = 6 + round_num*4
            else:
                hp = 2 + round_num*2

            zombies.append([float(x), float(y), random.randrange(4), hp, hp])
            return


def damage_cost():
    return 50 + damage_level*50


def speed_cost():
    return 50 + speed_level*50


def health_cost():
    return 50 + health_level*50


def buy_upgrade(kind):
    global money, damage_level, speed_level, health_level

    if kind == "damage" and money >= damage_cost():
        money -= damage_cost()
        damage_level += 1
        save_progress()

    elif kind == "speed" and money >= speed_cost():
        money -= speed_cost()
        speed_level += 1
        save_progress()

    elif kind == "health" and money >= health_cost():
        money -= health_cost()
        health_level += 1
        save_progress()


def select_weapon(i):
    global money, selected_weapon

    if i in owned_weapons:
        selected_weapon = i
        save_progress()
        return

    if money >= weapon_shop[i]["price"]:
        money -= weapon_shop[i]["price"]
        owned_weapons.append(i)
        selected_weapon = i
        save_progress()


def draw_shop():
    game.fill((20, 27, 32))
    draw_text("WEAPON SHOP", 320, 15, big, GREEN)
    draw_text("YOUR MONEY: $" + str(money), 370, 80, font, YELLOW)

    for i, w in enumerate(weapon_shop):
        col = i % 2
        row = i // 2
        x = 90 + col*410
        y = 125 + row*78
        rect = pygame.Rect(x, y, 350, 65)

        color = (40, 110, 65) if i == selected_weapon else (40, 50, 60)
        pygame.draw.rect(game, color, rect, border_radius=10)
        pygame.draw.rect(game, GREEN, rect, 2, border_radius=10)

        draw_text(w["name"], x+15, y+8)
        draw_text("Цена: $" + str(w["price"]), x+15, y+37, small, YELLOW)

        status = "SELECT" if i in owned_weapons else "BUY"

        if i == selected_weapon:
            status = "SELECTED"

        draw_text(status, x+245, y+22, small, WHITE)

    button("BACK", pygame.Rect(350, 455, 260, 55))


def controls():
    mx = 0
    my = 0
    fire = bool(fire_ids) or mouse_fire

    if joy_id is not None and joy_id in touches:
        x, y = touches[joy_id]
        dx = x - joy_start[0]
        dy = y - joy_start[1]
        dist = math.hypot(dx, dy)

        if dist > 8:
            mx = dx / max(65, dist)
            my = dy / max(65, dist)

    if mouse_joy:
        x, y = get_position(pygame.mouse.get_pos())
        dx = x - 145
        dy = y - (H-135)
        dist = math.hypot(dx, dy)

        if dist > 8:
            mx = dx / max(65, dist)
            my = dy / max(65, dist)

    keys = pygame.key.get_pressed()
    mx += keys[pygame.K_d] - keys[pygame.K_a]
    my += keys[pygame.K_s] - keys[pygame.K_w]
    fire = fire or keys[pygame.K_SPACE]

    dist = math.hypot(mx, my)

    if dist > 1:
        mx /= dist
        my /= dist

    return mx, my, fire


def update(dt):
    global spawn_timer, shoot_timer, kills
    global bosses, boss_started, round_num, spawned
    global state, money

    mx, my, fire = controls()

    speed = 210 + speed_level*25
    move_object(player, mx*speed*dt, my*speed*dt, 13)

    player[0] = max(20, min(W-20, player[0]))
    player[1] = max(20, min(H-20, player[1]))

    total = 4 + round_num*3

    if spawned < total and not bosses:
        spawn_timer += dt

        if spawn_timer > max(0.35, 1.1-round_num*0.035):
            spawn_zombie()
            spawned += 1
            spawn_timer = 0

    # СТРЕЛЬБА
    shoot_timer -= dt
    enemies = zombies[:]
    enemies.extend(bosses)

    if fire and enemies and shoot_timer <= 0:
        enemy = min(
            enemies,
            key=lambda z: math.hypot(
                z[0]-player[0],
                z[1]-player[1]
            )
        )

        angle = math.atan2(
            enemy[1]-player[1],
            enemy[0]-player[0]
        )

        damage = 1 + damage_level

        # БОНУС ЖАНЕЛЬ: +50% УРОН
        if selected_skin == 6:
            damage *= 1.5

        # ДРОБОВИК — ТРИ ПУЛИ
        if selected_weapon == 3:
            for spread in (-0.22, 0, 0.22):
                a = angle + spread
                bullets.append([
                    player[0],
                    player[1],
                    math.cos(a)*570,
                    math.sin(a)*570,
                    damage
                ])

            shoot_timer = 0.55

        else:
            bullets.append([
                player[0],
                player[1],
                math.cos(angle)*570,
                math.sin(angle)*570,
                damage
            ])

            fire_rates = {
                0: 0.22,
                1: 0.30,
                2: 0.10,
                4: 0.075,
                5: 0.45,
                6: 0.12,
                7: 0.045
            }

            shoot_timer = fire_rates.get(selected_weapon, 0.22)

    # ПУЛИ И ПОПАДАНИЯ
    for b in bullets[:]:
        b[0] += b[2]*dt
        b[1] += b[3]*dt

        if not (0 <= b[0] <= W and 0 <= b[1] <= H):
            bullets.remove(b)
            continue

        hit = False

        for z in zombies[:]:
            if math.hypot(b[0]-z[0], b[1]-z[1]) < 22:
                z[3] -= b[4]
                bullets.remove(b)
                hit = True

                if z[3] <= 0:
                    zombies.remove(z)
                    kills += 1

                    reward = 20 if selected_map == 1 else 10
                    coins.append([z[0], z[1], reward, 0.0])

                break

        if not hit and b in bullets:
            for boss in bosses[:]:
                if math.hypot(b[0]-boss[0], b[1]-boss[1]) < 45:
                    boss[2] -= b[4]
                    bullets.remove(b)
                    break

    # ДВИЖЕНИЕ ЗОМБИ
    for z in zombies:
        dx = player[0]-z[0]
        dy = player[1]-z[1]
        dist = max(1, math.hypot(dx, dy))

        if selected_map == 1:
            zombie_speed = 85 + round_num*7
            contact_damage = 25 + round_num*3
        else:
            zombie_speed = 52 + round_num*5
            contact_damage = 15 + round_num*2

        move_object(
            z,
            dx/dist*zombie_speed*dt,
            dy/dist*zombie_speed*dt,
            14
        )

        if dist < 30:
            player[2] -= contact_damage*dt

    # СОЗДАНИЕ БОССОВ
    if spawned >= total and not zombies and not bosses and not boss_started:
        if selected_map == 1:
            hp = 220 + round_num*90

            bosses = [
                [230.0, 150.0, hp, hp],
                [730.0, 380.0, hp, hp]
            ]
        else:
            hp = 100 + round_num*50
            bosses = [[480.0, 80.0, hp, hp]]

        for boss in bosses:
            for _ in range(40):
                if not blocked(boss[0], boss[1], 25):
                    break

                boss[0] += 35

                if boss[0] > W-40:
                    boss[0] = 80
                    boss[1] += 35

                if boss[1] > H-40:
                    boss[1] = 100

        boss_started = True

    # ДВИЖЕНИЕ БОССОВ И НАГРАДЫ
    for boss in bosses[:]:
        dx = player[0]-boss[0]
        dy = player[1]-boss[1]
        dist = max(1, math.hypot(dx, dy))

        # БОССЫ ПУСТЫНИ СТАЛИ МЕДЛЕННЕЕ
        boss_speed = 65

        move_boss(boss, dx, dy, boss_speed, dt)

        if dist < 55:
            boss_damage = 32 if selected_map == 1 else 20
            player[2] -= (boss_damage+round_num*2)*dt

        if boss[2] <= 0:
            reward = 200 if selected_map == 1 else 100
            coins.append([boss[0], boss[1], reward, 0.0])
            bosses.remove(boss)

    # СЛЕДУЮЩИЙ РАУНД
    if boss_started and not bosses:
        round_num += 1
        kills = 0
        spawned = 0
        zombies.clear()
        bullets.clear()
        boss_started = False

        player[2] = min(
            get_max_health(),
            player[2] + 30
        )

    # ПОДБОР МОНЕТ
    for c in coins[:]:
        c[3] += dt
        dist = math.hypot(player[0]-c[0], player[1]-c[1])

        if dist < 27:
            money += c[2]
            coins.remove(c)
            save_progress()

    if player[2] <= 0:
        state = "gameover"


def draw_coins():
    for c in coins:
        x = int(c[0])
        y = int(c[1] - abs(math.sin(c[3]*5))*6)

        pygame.draw.circle(game, (130, 85, 10), (x, y), 12)
        pygame.draw.circle(game, (255, 205, 35), (x, y), 9)
        pygame.draw.circle(game, (255, 240, 120), (x-3, y-3), 3)

        draw_text("$", x-4, y-8, small, (120, 75, 5))


def draw_game():
    draw_location()
    draw_coins()

    for z in zombies:
        draw_zombie(int(z[0]), int(z[1]), z[2])

    for i, boss in enumerate(bosses):
        draw_boss(
            int(boss[0]), int(boss[1]),
            boss[2], boss[3],
            i == 1
        )

    for b in bullets:
        pygame.draw.circle(game, YELLOW, (int(b[0]), int(b[1])), 6)

    draw_player(int(player[0]), int(player[1]))

    draw_text("ROUND: "+str(round_num), 20, 12, font, YELLOW)
    draw_text("KILLS: "+str(kills), 20, 44)
    draw_text("HP: "+str(max(0, int(player[2]))), 20, 76, font, GREEN)
    draw_text("$ "+str(money), 20, 108, font, YELLOW)

    if selected_map == 1:
        draw_text("DESERT: HARD MODE", 20, 190, small, YELLOW)

    pygame.draw.rect(game, (65, 25, 25), (20, 145, 180, 12))

    pygame.draw.rect(
        game, GREEN,
        (
            20, 145,
            int(180*max(0, player[2])/get_max_health()),
            12
        )
    )

    draw_text("WEAPON: "+weapon_shop[selected_weapon]["name"], 20, 165, small, YELLOW)

    pygame.draw.circle(game, (55, 65, 80), (145, H-135), 65, 5)
    pygame.draw.circle(game, (90, 110, 135), (145, H-135), 24)
    pygame.draw.circle(game, (120, 45, 45), (W-120, H-125), 65, 5)
    draw_text("FIRE", W-153, H-137)

    pygame.draw.rect(game, (55, 65, 80), (W-95, 15, 75, 42), border_radius=8)
    draw_text("||", W-72, 20)


def draw_menu():
    draw_location()

    pygame.draw.rect(
        game, (12, 18, 22),
        (145, 10, 670, 520),
        border_radius=22
    )

    draw_text("ZOMBIE SURVIVAL", 235, 25, big, GREEN)
    draw_text(map_shop[selected_map]["name"].upper(), 350, 90)
    draw_text("YOUR MONEY: $"+str(money), 385, 125, font, YELLOW)

    button("PLAY", pygame.Rect(350, 165, 260, 48))
    button("UPGRADES", pygame.Rect(350, 222, 260, 48))
    button("WEAPON SHOP", pygame.Rect(350, 279, 260, 48))
    button("SKIN SHOP", pygame.Rect(350, 336, 260, 48))
    button("MAPS", pygame.Rect(350, 393, 260, 48))


def draw_upgrades():
    game.fill((23, 30, 35))
    draw_text("PLAYER UPGRADES", 275, 45, big, GREEN)
    draw_text("YOUR MONEY: $"+str(money), 365, 125, font, YELLOW)

    draw_text("DAMAGE LEVEL: "+str(damage_level), 170, 195)
    button("BUY $"+str(damage_cost()), pygame.Rect(590, 180, 200, 50))

    draw_text("SPEED LEVEL: "+str(speed_level), 170, 270)
    button("BUY $"+str(speed_cost()), pygame.Rect(590, 255, 200, 50))

    draw_text("HEALTH LEVEL: "+str(health_level), 170, 345)
    button("BUY $"+str(health_cost()), pygame.Rect(590, 330, 200, 50))

    button("BACK", pygame.Rect(350, 425, 260, 65))


def draw():
    game.fill(DARK)

    if state == "menu":
        draw_menu()
    elif state == "upgrades":
        draw_upgrades()
    elif state == "game":
        draw_game()
    elif state == "shop":
        draw_shop()
    elif state == "skins":
        draw_skin_shop()
    elif state == "maps":
        draw_map_shop()
    elif state == "pause":
        draw_game()

        pygame.draw.rect(game, (10, 15, 20), (260, 145, 440, 260), border_radius=20)
        draw_text("PAUSED", 385, 175, big, YELLOW)

        button("CONTINUE", pygame.Rect(330, 255, 300, 55))
        button("MENU", pygame.Rect(330, 330, 300, 55))

    elif state == "gameover":
        game.fill((20, 25, 30))
        draw_text("GAME OVER", 315, 130, big, RED)
        draw_text("ROUND: "+str(round_num), 400, 220)
        draw_text("MONEY: $"+str(money), 400, 255, font, YELLOW)

        button("RETRY", pygame.Rect(350, 310, 260, 60))
        button("MENU", pygame.Rect(350, 390, 260, 60))


def tap(pos):
    global state

    x, y = get_position(pos)

    if state == "menu":
        if pygame.Rect(350, 165, 260, 48).collidepoint(x, y):
            start_game()
            state = "game"

        elif pygame.Rect(350, 222, 260, 48).collidepoint(x, y):
            state = "upgrades"

        elif pygame.Rect(350, 279, 260, 48).collidepoint(x, y):
            state = "shop"

        elif pygame.Rect(350, 336, 260, 48).collidepoint(x, y):
            state = "skins"

        elif pygame.Rect(350, 393, 260, 48).collidepoint(x, y):
            state = "maps"

    elif state == "maps":
        if pygame.Rect(350, 445, 260, 60).collidepoint(x, y):
            state = "menu"
            return

        for i in range(len(map_shop)):
            rect = pygame.Rect(150, 160+i*125, 660, 95)

            if rect.collidepoint(x, y):
                select_map(i)
                return

    elif state == "upgrades":
        if pygame.Rect(590, 180, 200, 50).collidepoint(x, y):
            buy_upgrade("damage")

        elif pygame.Rect(590, 255, 200, 50).collidepoint(x, y):
            buy_upgrade("speed")

        elif pygame.Rect(590, 330, 200, 50).collidepoint(x, y):
            buy_upgrade("health")

        elif pygame.Rect(350, 425, 260, 65).collidepoint(x, y):
            state = "menu"

    elif state == "game":
        if pygame.Rect(W-95, 15, 75, 42).collidepoint(x, y):
            state = "pause"

    elif state == "shop":
        if pygame.Rect(350, 455, 260, 55).collidepoint(x, y):
            state = "menu"
            return

        for i in range(len(weapon_shop)):
            col = i % 2
            row = i // 2
            rect = pygame.Rect(90+col*410, 125+row*78, 350, 65)

            if rect.collidepoint(x, y):
                select_weapon(i)
                return

    elif state == "skins":
        if pygame.Rect(350, 455, 260, 55).collidepoint(x, y):
            state = "menu"
            return

        for i in range(len(skin_shop)):
            col = i % 2
            row = i // 2
            rect = pygame.Rect(90+col*410, 115+row*85, 350, 75)

            if rect.collidepoint(x, y):
                select_skin(i)
                return

    elif state == "pause":
        if pygame.Rect(330, 255, 300, 55).collidepoint(x, y):
            state = "game"

        elif pygame.Rect(330, 330, 300, 55).collidepoint(x, y):
            save_progress()
            state = "menu"

    elif state == "gameover":
        if pygame.Rect(350, 310, 260, 60).collidepoint(x, y):
            start_game()
            state = "game"

        elif pygame.Rect(350, 390, 260, 60).collidepoint(x, y):
            save_progress()
            state = "menu"


running = True

while running:
    dt = min(clock.tick(60)/1000, 0.04)

    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            save_progress()
            running = False

        elif event.type == pygame.KEYDOWN:
            if event.key == pygame.K_ESCAPE:
                if state == "game":
                    state = "pause"
                elif state == "pause":
                    state = "game"

        elif event.type == pygame.FINGERDOWN:
            pos = (event.x*SW, event.y*SH)
            touches[event.finger_id] = pos
            gx, gy = get_position(pos)

            if state == "game":
                if pygame.Rect(W-95, 15, 75, 42).collidepoint(gx, gy):
                    tap(pos)

                elif gx < W//2:
                    joy_id = event.finger_id
                    joy_start = (gx, gy)

                else:
                    fire_ids.add(event.finger_id)

            else:
                tap(pos)

        elif event.type == pygame.FINGERMOTION:
            if event.finger_id in touches:
                touches[event.finger_id] = (event.x*SW, event.y*SH)

        elif event.type == pygame.FINGERUP:
            touches.pop(event.finger_id, None)
            fire_ids.discard(event.finger_id)

            if event.finger_id == joy_id:
                joy_id = None

        elif event.type == pygame.MOUSEBUTTONDOWN:
            pos = event.pos
            gx, gy = get_position(pos)

            if state == "game":
                if pygame.Rect(W-95, 15, 75, 42).collidepoint(gx, gy):
                    tap(pos)

                elif gx < W//2:
                    mouse_joy = True

                else:
                    mouse_fire = True

            else:
                tap(pos)

        elif event.type == pygame.MOUSEBUTTONUP:
            mouse_joy = False
            mouse_fire = False

    if state == "game":
        update(dt)

    draw()

    if portrait:
        rotated = pygame.transform.rotate(game, -90)
        rotated = pygame.transform.smoothscale(rotated, (SW, SH))
        screen.blit(rotated, (0, 0))
    else:
        scaled = pygame.transform.smoothscale(game, (SW, SH))
        screen.blit(scaled, (0, 0))

    pygame.display.flip()

save_progress()
pygame.quit()
sys.exit()
