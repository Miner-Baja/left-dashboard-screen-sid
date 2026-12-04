SET(SOURCES ui_Screen1.c
    ui.c
    ui_comp_hook.c
    ui_helpers.c
    fonts/ui_font_INDICATORS.c
    fonts/ui_font_MPHFONT192.c
    fonts/ui_font_RPMFONT62.c
    fonts/ui_font_RPMLABELFONT.c
    fonts/ui_font_RPMVisualizer48.c
    fonts/ui_font_TIMERFONT62.c)

add_library(ui ${SOURCES})
