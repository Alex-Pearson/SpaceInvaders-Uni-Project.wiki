Next is the collision for the player hitting the invader or barrier.

It detects when a bullet hits an invader or barrier, it then removes them from the game. When the player hits an invader it also gives them 10 points.

 # Collision detection: bullet vs invader
        for inv in invaders[:]:
            if bullet.colliderect(inv["rect"]):
                invaders.remove(inv)
                bullets.remove(bullet)
                score += 10   
                break

        for block in barriers[:]:
            if bullet.colliderect(block):
                barriers.remove(block)
                bullets.remove(bullet)
                break        