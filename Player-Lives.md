Here we define how many lives the player has, it dictates how much time they are invulnerable for after being hit, how long the flash interval is when after being hit by the invader.

#This code is for the players lives
player_lives = 3
player_respawn_time = 2000   # 2 seconds of invincibility after hit
player_last_hit = 0
player_alive = True
player_flash_interval = 150   # milliseconds between flashes


# Bullet hits player
        if eb.colliderect(player_rect) and player_alive:
            enemy_bullets.remove(eb)

player_lives -= 1
            player_alive = False
            player_last_hit = pygame.time.get_ticks()

            player_rect.midbottom = (WIDTH // 2, HEIGHT - 10)

            if player_lives <= 0: # if the player score reaches 0 it will run the game_over_screen function
                game_over_screen(score)