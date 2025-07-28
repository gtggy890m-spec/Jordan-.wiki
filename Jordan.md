if check_win(2):
    return 10 - depth
elif check_win(1):
    return depth - 10
elif is_board_full():
    return 0
if game_over:
    # رسم طبقة شبه شفافة
    s = pygame.Surface((WIDTH, HEIGHT))
    s.set_alpha(180)  # شفافية
    s.fill(WHITE)
    screen.blit(s, (0,0))

    if check_win(1):
        message = "You win!"
        color = RED
    elif check_win(2):
        message = "AI wins!"
        color = BLUE
    else:
        message = "Game Draw!"
        color = BLACK

    font = pygame.font.Font(None, 74)
    text = font.render(message, True, color)
    text_rect = text.get_rect(center=(WIDTH//2, HEIGHT//2))
    screen.blit(text, text_rect)

    # إضافة نص لإعادة التشغيل أو الخروج؟
    # لكن في هذا الكود البسيط، سنكتفي بإغلاق النافذة للخروج.

pygame.display.update()