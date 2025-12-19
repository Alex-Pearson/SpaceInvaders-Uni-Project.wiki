The player controls the defender with the left and right arrow keys on the keyboard.

This part of the code detects when the player is pressing either key, if the player is too far to either side of the screen it stops them.

**_keys = pygame.key.get_pressed()_**
    **_if keys[pygame.K_LEFT] and player_rect.left > 0:_**
        **_player_rect.x -= player_speed_**
    **_if keys[pygame.K_RIGHT] and player_rect.right < WIDTH:_**
        **_player_rect.x += player_speed_**


This next part of the code, fires a bullet when the space bar is pressed. It limits the number of bullets on screen to 2 at a time, adds a 1 second cool down for shooting, and removes the bullet it if gets to the top of the screen

_** Shooting bullets with space bar (max 2 bullets, 1s delay)**_
    _**current_time = pygame.time.get_ticks()**_
    _**if keys[pygame.K_SPACE]:**_
        _**if len(bullets) < 2 and current_time - last_shot_time > shot_delay:**_
            _**bullet_rect = pygame.Rect(player_rect.centerx - 5, player_rect.top, 5, 20)**_
            _**bullets.append(bullet_rect)**_
            _**last_shot_time = current_time  # reset cooldown timer**_

_**for bullet in bullets[:]:**_
        _**bullet.y += bullet_speed**_
        _**if bullet.bottom < 0:**_
            _**bullets.remove(bullet**_