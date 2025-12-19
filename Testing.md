To help with testing, 

I added:

_* speed_text = font.render(f"Speed delay: {invader_step_time} ms", True, (0, 255, 0))_
_* screen.blit(speed_text, (10, 90))_

This was for testing the invader speed to make sure they sped up.

# i've added this for debugging quicker so i don't have to run out of lives 
* _if keys[pygame.K_t]:_
*     _game_over_screen(score)_

* _if keys[pygame.K_r]:_
*     _reset_invaders()_

I assigned R to reset the invader to make sure they all were being added back after being shot.

K was assigned so I could quickly get to the game over screen.


These binds and display are not present in the final version.

