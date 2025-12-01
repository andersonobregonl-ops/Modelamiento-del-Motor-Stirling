import pygame
import math
import random

# --- Configuración Inicial ---
pygame.init()
pygame.font.init() # Inicializar el módulo de fuentes

ANCHO, ALTO = 800, 600
PANTALLA = pygame.display.set_mode((ANCHO, ALTO))
pygame.display.set_caption("Simulación de Motor Stirling v12 (Presentación)")
RELOJ = pygame.time.Clock()
FPS = 60

# --- Estado de la Simulación ---
pausado = False
tiempo_animacion = 0
ultimo_tiempo = pygame.time.get_ticks()

# --- Colores ---
BLANCO = (255, 255, 255)
CELESTE = (173, 216, 230)
NEGRO = (0, 0, 0) # Para bordes
AMARILLO_SOL = (255, 223, 0)
GRIS_OSCURO = (50, 50, 50)
ROJO_RAYO = (255, 100, 0)
NARANJA_FOCO = (255, 165, 0)
GRIS_METAL = (150, 150, 150)
GRIS_CONDUCTOR = (100, 100, 100)
GRIS_DESPLAZADOR = (120, 120, 120)
ROJO_CALIENTE = (255, 0, 0)
AZUL_FRIO = (0, 0, 200)
GRIS_FONDO_TITULO = (60, 60, 60, 200) # Fondo oscuro semitransparente
# <<< MODIFICADO: Colores para el estado de pausa >>>
ROJO_ESTADO = (200, 0, 0)
VERDE_ESTADO = (0, 150, 0)


# --- Fuentes y Textos ---
try:
    TITULO_FONT = pygame.font.SysFont('Arial', 30, bold=True)
    ETIQUETA_FONT = pygame.font.SysFont('Arial', 16, bold=True)
    PAUSA_FONT = pygame.font.SysFont('Arial', 24, bold=True)
except:
    TITULO_FONT = pygame.font.Font(None, 36)
    ETIQUETA_FONT = pygame.font.Font(None, 22)
    PAUSA_FONT = pygame.font.Font(None, 30)

# --- Título ---
TITULO_TEXTO = "MODELAMIENTO DEL MOTOR STIRLING SOLAR"
TITULO_SURFACE = TITULO_FONT.render(TITULO_TEXTO, True, BLANCO)
TITULO_RECT_INNER = TITULO_SURFACE.get_rect(center=(ANCHO // 2, 40))
TITULO_RECT_OUTER = TITULO_RECT_INNER.inflate(20, 20) # Añadir padding

# --- Etiquetas ---
# <<< MODIFICADO: Se eliminan ETIQUETA_SOL y ETIQUETA_FOCO >>>
ETIQUETA_CONCENTRADOR = ETIQUETA_FONT.render("CONCENTRADOR SOLAR", True, NEGRO)

# <<< MODIFICADO: Textos de estado de pausa pre-renderizados >>>
TEXTO_ESTADO_PAUSADO = PAUSA_FONT.render("Pausa = P", True, VERDE_ESTADO)
TEXTO_ESTADO_ACTIVO = PAUSA_FONT.render("Pausa = P", True, ROJO_ESTADO)

# --- Coordenadas y Constantes ---

# 1. Sol
# ... (código existente sin cambios) ...
SOL_RADIO = 30
SOL_X = ANCHO // 4 - SOL_RADIO // 2
SOL_Y = ALTO // 8
SOL_POS = (SOL_X, SOL_Y)

# 2. Concentrador Parabólico
# ... (código existente sin cambios) ...
P_FOCAL = 80
LONGITUD_ARCO = 250
ALTURA_ARCO = 60
PUNTO_INICIO_CURVA_X = 50
PUNTO_INICIO_CURVA_Y = ALTO - 150
P_INICIO_CURVA = (PUNTO_INICIO_CURVA_X, PUNTO_INICIO_CURVA_Y)
PUNTO_FINAL_CURVA_X = PUNTO_INICIO_CURVA_X + LONGITUD_ARCO
PUNTO_FINAL_CURVA_Y = PUNTO_INICIO_CURVA_Y + 50
P_FINAL_CURVA = (PUNTO_FINAL_CURVA_X, PUNTO_FINAL_CURVA_Y)
PUNTO_CONTROL_CURVA_X = PUNTO_INICIO_CURVA_X + LONGITUD_ARCO // 2
PUNTO_CONTROL_CURVA_Y = PUNTO_INICIO_CURVA_Y + ALTURA_ARCO

# 3. Foco (Punto caliente)
# ... (código existente sin cambios) ...
FOCO_X = ANCHO // 2 + 50
FOCO_Y = ALTO - 200
FOCO_POS = (FOCO_X, FOCO_Y)
FOCO_RADIO = 8

# 4. Componentes Motor Stirling
# ... (código existente sin cambios) ...
CONDUCTOR_ANCHO = 15
CONDUCTOR_ALTO = 50
CILINDRO_REG_ANCHO = 140
CILINDRO_REG_ALTO = 60
CILINDRO_POT_ANCHO = 80
CILINDRO_POT_ALTO = 55
CILINDRO_REG_X = FOCO_X
CILINDRO_REG_Y = FOCO_Y - CILINDRO_REG_ALTO
CONDUCTOR_X = (CILINDRO_REG_X + CILINDRO_REG_ANCHO) - CONDUCTOR_ANCHO
CONDUCTOR_Y = CILINDRO_REG_Y - CONDUCTOR_ALTO
CILINDRO_POT_Y = CONDUCTOR_Y - CILINDRO_POT_ALTO
CILINDRO_POT_X = CONDUCTOR_X

# 5. Constantes de la Manivela y Pistones
# ... (código existente sin cambios) ...
RADIO_MANIVELA_POT = 25 # <<< Radio solo para el pistón de potencia
CENTRO_MANIVELA_X = CILINDRO_POT_X + CILINDRO_POT_ANCHO + 50
CENTRO_MANIVELA_Y = (CILINDRO_POT_Y + FOCO_Y) // 2

# 5.1 Pistón de Potencia (Horizontal)
# ... (código existente sin cambios) ...
LONGITUD_BIELA_POT = 99
PISTON_POT_ANCHO = 12
PISTON_POT_ALTO = CILINDRO_POT_ALTO - 10
PISTON_POT_Y_FIJO = CILINDRO_POT_Y + CILINDRO_POT_ALTO // 2

# 5.2 Pistón Desplazador (Horizontal)
# ... (código existente sin cambios) ...
PISTON_DESP_PADDING = 5 # <<< Margen deseado a cada lado
PISTON_DESP_ANCHO = 60
PISTON_DESP_ALTO = 40
PISTON_DESP_Y_FIJO = CILINDRO_REG_Y + CILINDRO_REG_ALTO // 2

# <<< INICIO BLOQUE CORREGIDO (v10.1): Calcular recorrido y biela del pistón desplazador >>>
# ... (código existente sin cambios) ...
RECORRIDO_DESP = CILINDRO_REG_ANCHO - PISTON_DESP_ANCHO - (2 * PISTON_DESP_PADDING)
RADIO_MANIVELA_DESP = RECORRIDO_DESP / 2 # 35.0
CENTRO_RECORRIDO_PISTON_X = CILINDRO_REG_X + (CILINDRO_REG_ANCHO / 2)
LONGITUD_BIELA_DESP = CENTRO_MANIVELA_X - CENTRO_RECORRIDO_PISTON_X
# <<< FIN BLOQUE CORREGIDO >>>


# 6. Rayos solares
# ... (código existente sin cambios) ...
NUM_RAYOS = 15
RAYOS = []
RAYO_GROSOR = 1
RAYO_SEGMENTO_LONGITUD = 0.2
RAYO_LONGITUD_MAX = 2.0

# --- Creación de la superficie con gradiente ---
# ... (código existente sin cambios) ...
SUPERFICIE_REGENERADOR = pygame.Surface((CILINDRO_REG_ANCHO, CILINDRO_REG_ALTO))
def crear_gradiente_regenerador():
    for x in range(CILINDRO_REG_ANCHO):
        t = x / (CILINDRO_REG_ANCHO - 1) 
        r = int(ROJO_CALIENTE[0] * (1 - t) + AZUL_FRIO[0] * t)
        g = int(ROJO_CALIENTE[1] * (1 - t) + AZUL_FRIO[1] * t)
        b = int(ROJO_CALIENTE[2] * (1 - t) + AZUL_FRIO[2] * t)
        pygame.draw.line(SUPERFICIE_REGENERADOR, (r, g, b), (x, 0), (x, CILINDRO_REG_ALTO))
crear_gradiente_regenerador()


# --- Funciones de Geometría y Dibujo ---

def get_punto_bezier_cuadratica(p0, p1, p2, t):
# ... (código existente sin cambios) ...
    x = (1 - t)**2 * p0[0] + 2 * (1 - t) * t * p1[0] + t**2 * p2[0]
    y = (1 - t)**2 * p0[1] + 2 * (1 - t) * t * p1[1] + t**2 * p2[1]
    return int(x), int(y)

# <<< MODIFICADO: Grosor de línea aumentado a 12 >>>
def dibujar_concentrador(pantalla):
# ... (código existente sin cambios) ...
    puntos_parabola = []
    for i in range(100):
        t = i / 99.0
        punto = get_punto_bezier_cuadratica(P_INICIO_CURVA, (PUNTO_CONTROL_CURVA_X, PUNTO_CONTROL_CURVA_Y), P_FINAL_CURVA, t)
        puntos_parabola.append(punto)
    if len(puntos_parabola) > 1:
        pygame.draw.aalines(pantalla, GRIS_OSCURO, False, puntos_parabola, 12)

def dibujar_sol(pantalla, pos, radio, tiempo):
# ... (código existente sin cambios) ...
    for i in range(radio, 0, -1):
        factor = i / radio
        color = (int(255), int(255 * factor + 230 * (1 - factor)), int(80 * factor + 0 * (1 - factor)))
        pygame.draw.circle(pantalla, color, pos, i)
    num_rayos = 12
    longitud_rayo = radio + 10
    for i in range(num_rayos):
        angulo = (i * (2 * math.pi / num_rayos)) + tiempo * 0.01
        x1 = pos[0] + math.cos(angulo) * radio
        y1 = pos[1] + math.sin(angulo) * radio
        x2 = pos[0] + math.cos(angulo) * longitud_rayo
        y2 = pos[1] + math.sin(angulo) * longitud_rayo
        pygame.draw.line(pantalla, (255, 240, 100), (x1, y1), (x2, y2), 2)

# <<< MODIFICADA: Para dibujar flechas y etiquetas >>>
def dibujar_etiquetas(pantalla):
    # <<< MODIFICADO: Se elimina etiqueta SOL >>>

    # 2. Etiqueta CONCENTRADOR
    punto_medio_parabola = get_punto_bezier_cuadratica(P_INICIO_CURVA, (PUNTO_CONTROL_CURVA_X, PUNTO_CONTROL_CURVA_Y), P_FINAL_CURVA, 0.5)
    texto_pos_conc = (punto_medio_parabola[0] + 10, punto_medio_parabola[1] + 40)
    flecha_inicio_conc = (texto_pos_conc[0], texto_pos_conc[1] + ETIQUETA_CONCENTRADOR.get_height() // 2)
    flecha_fin_conc = (punto_medio_parabola[0] + 5, punto_medio_parabola[1] + 5)
    pantalla.blit(ETIQUETA_CONCENTRADOR, texto_pos_conc)
    pygame.draw.line(pantalla, NEGRO, flecha_inicio_conc, flecha_fin_conc, 2)
    pygame.draw.circle(pantalla, NEGRO, flecha_fin_conc, 3)

    # <<< MODIFICADO: Se elimina etiqueta FOCO >>>

# --- FUNCIÓN DE DIBUJO DEL MOTOR ACTUALIZADA ---
def dibujar_motor_stirling(pantalla, tiempo):
# ... (código existente sin cambios) ...
    
    # --- 1. Dibujar Componentes Estáticos (Cilindros) ---
    pantalla.blit(SUPERFICIE_REGENERADOR, (CILINDRO_REG_X, CILINDRO_REG_Y))
# ... (código existente sin cambios) ...
    pygame.draw.rect(pantalla, NEGRO, (CILINDRO_REG_X, CILINDRO_REG_Y, CILINDRO_REG_ANCHO, CILINDRO_REG_ALTO), 2)
    pygame.draw.rect(pantalla, GRIS_METAL, (CILINDRO_POT_X, CILINDRO_POT_Y, CILINDRO_POT_ANCHO, CILINDRO_POT_ALTO))
    pygame.draw.rect(pantalla, NEGRO, (CILINDRO_POT_X, CILINDRO_POT_Y, CILINDRO_POT_ANCHO, CILINDRO_POT_ALTO), 2)
    pygame.draw.rect(pantalla, GRIS_CONDUCTOR, (CONDUCTOR_X, CONDUCTOR_Y, CONDUCTOR_ANCHO, CONDUCTOR_ALTO))

    # --- 2. Calcular Ángulos de Manivela ---
# ... (código existente sin cambios) ...
    velocidad_rotacion = 0.1
    angulo_pot_rad = math.radians(tiempo * velocidad_rotacion)
    angulo_desp_rad = angulo_pot_rad + math.radians(90) # Desfase de 90 grados

    # --- 3. Calcular y Dibujar Pistón de Potencia (Horizontal) ---
# ... (código existente sin cambios) ...
    punto_pin_pot_x = CENTRO_MANIVELA_X + RADIO_MANIVELA_POT * math.cos(angulo_pot_rad)
    punto_pin_pot_y = CENTRO_MANIVELA_Y + RADIO_MANIVELA_POT * math.sin(angulo_pot_rad)
    
    piston_pot_x_centro = punto_pin_pot_x - LONGITUD_BIELA_POT
# ... (código existente sin cambios) ...
    
    punto_conexion_pot_x = punto_pin_pot_x
    punto_conexion_pot_y = PISTON_POT_Y_FIJO

    piston_pot_rect = pygame.Rect(
# ... (código existente sin cambios) ...
        piston_pot_x_centro - PISTON_POT_ANCHO // 2,
        PISTON_POT_Y_FIJO - PISTON_POT_ALTO // 2,
        PISTON_POT_ANCHO,
        PISTON_POT_ALTO
    )
    
    pygame.draw.line(pantalla, GRIS_CONDUCTOR, 
                     (punto_pin_pot_x, punto_pin_pot_y), 
# ... (código existente sin cambios) ...
                     (punto_conexion_pot_x, punto_conexion_pot_y), 4)
    pygame.draw.line(pantalla, GRIS_CONDUCTOR, 
                     (punto_conexion_pot_x, punto_conexion_pot_y), 
                     (piston_pot_x_centro, PISTON_POT_Y_FIJO), 4)
    pygame.draw.rect(pantalla, GRIS_OSCURO, piston_pot_rect)

    # --- 4. MODIFICADO: Calcular y Dibujar Pistón Desplazador (Horizontal) ---
# ... (código existente sin cambios) ...
    punto_pin_desp_x = CENTRO_MANIVELA_X + RADIO_MANIVELA_DESP * math.cos(angulo_desp_rad)
    punto_pin_desp_y = CENTRO_MANIVELA_Y + RADIO_MANIVELA_DESP * math.sin(angulo_desp_rad)

    piston_desp_x_centro = punto_pin_desp_x - LONGITUD_BIELA_DESP

    punto_conexion_desp_x = punto_pin_desp_x
# ... (código existente sin cambios) ...
    punto_conexion_desp_y = PISTON_DESP_Y_FIJO
    
    piston_desp_rect = pygame.Rect(
        piston_desp_x_centro - PISTON_DESP_ANCHO // 2,
# ... (código existente sin cambios) ...
        PISTON_DESP_Y_FIJO - PISTON_DESP_ALTO // 2,
        PISTON_DESP_ANCHO,
        PISTON_DESP_ALTO
    )
    
    pygame.draw.line(pantalla, GRIS_CONDUCTOR, 
# ... (código existente sin cambios) ...
                     (punto_pin_desp_x, punto_pin_desp_y), 
                     (punto_conexion_desp_x, punto_conexion_desp_y), 4)
    pygame.draw.line(pantalla, GRIS_CONDUCTOR, 
                     (punto_conexion_desp_x, punto_conexion_desp_y), 
# ... (código existente sin cambios) ...
                     (piston_desp_x_centro, PISTON_DESP_Y_FIJO), 4)
    pygame.draw.rect(pantalla, GRIS_DESPLAZADOR, piston_desp_rect)


    # --- 5. Dibujar Manivela (Encima de las bielas) ---
    pygame.draw.line(pantalla, GRIS_OSCURO, (CENTRO_MANIVELA_X, CENTRO_MANIVELA_Y), (punto_pin_pot_x, punto_pin_pot_y), 5)
# ... (código existente sin cambios) ...
    pygame.draw.line(pantalla, GRIS_OSCURO, (CENTRO_MANIVELA_X, CENTRO_MANIVELA_Y), (punto_pin_desp_x, punto_pin_desp_y), 5)
    pygame.draw.circle(pantalla, GRIS_OSCURO, (CENTRO_MANIVELA_X, CENTRO_MANIVELA_Y), 6)


# --- Clase Rayo ---
class Rayo:
# ... (código existente sin cambios) ...
    def __init__(self, start_pos):
        self.start = start_pos
        self.t_impacto = random.uniform(0.1, 0.9)
# ... (código existente sin cambios) ...
        self.end_parabola = get_punto_bezier_cuadratica(P_INICIO_CURVA, (PUNTO_CONTROL_CURVA_X, PUNTO_CONTROL_CURVA_Y), P_FINAL_CURVA, self.t_impacto)
        self.end_foco = FOCO_POS
        self.anim_factor = random.uniform(0.1, 0.5)
        self.longitud = random.uniform(0, RAYO_LONGITUD_MAX)

    def actualizar_animacion(self):
# ... (código existente sin cambios) ...
        self.longitud = (self.longitud + self.anim_factor * 0.05) % RAYO_LONGITUD_MAX

    def dibujar(self, pantalla):
# ... (código existente sin cambios) ...
        vector_x = self.end_parabola[0] - SOL_POS[0]
        vector_y = self.end_parabola[1] - SOL_POS[1]
        dist = math.hypot(vector_x, vector_y)
# ... (código existente sin cambios) ...
        if dist == 0: return

        start_ray_x = SOL_POS[0] + vector_x * SOL_RADIO / dist
        start_ray_y = SOL_POS[1] + vector_y * SOL_RADIO / dist

        if self.longitud < 1.0:
# ... (código existente sin cambios) ...
            head_longitud_factor = self.longitud
            tail_longitud_factor = max(0, self.longitud - RAYO_SEGMENTO_LONGITUD)
            incidente_head_x = start_ray_x + (self.end_parabola[0] - start_ray_x) * head_longitud_factor
# ... (código existente sin cambios) ...
            incidente_head_y = start_ray_y + (self.end_parabola[1] - start_ray_y) * head_longitud_factor
            incidente_tail_x = start_ray_x + (self.end_parabola[0] - start_ray_x) * tail_longitud_factor
            incidente_tail_y = start_ray_y + (self.end_parabola[1] - start_ray_y) * tail_longitud_factor
            pygame.draw.line(pantalla, ROJO_RAYO, (int(incidente_tail_x), int(incidente_tail_y)),
# ... (código existente sin cambios) ...
                             (int(incidente_head_x), int(incidente_head_y)), RAYO_GROSOR)

        if self.longitud > 1.0:
            reflect_longitud_factor = self.longitud - 1.0
# ... (código existente sin cambios) ...
            reflect_head_longitud = reflect_longitud_factor
            reflect_tail_longitud = max(0, reflect_longitud_factor - RAYO_SEGMENTO_LONGITUD)
            rayo_foco_head_x = self.end_parabola[0] + (self.end_foco[0] - self.end_parabola[0]) * reflect_head_longitud
# ... (código existente sin cambios) ...
            rayo_foco_head_y = self.end_parabola[1] + (self.end_foco[1] - self.end_parabola[1]) * reflect_head_longitud
            rayo_foco_tail_x = self.end_parabola[0] + (self.end_foco[0] - self.end_parabola[0]) * reflect_tail_longitud
            rayo_foco_tail_y = self.end_parabola[1] + (self.end_foco[1] - self.end_parabola[1]) * reflect_tail_longitud
            pygame.draw.line(pantalla, ROJO_RAYO, (int(rayo_foco_tail_x), int(rayo_foco_tail_y)),
# ... (código existente sin cambios) ...
                             (int(rayo_foco_head_x), int(rayo_foco_head_y)), RAYO_GROSOR)

# Inicializar rayos
for _ in range(NUM_RAYOS):
# ... (código existente sin cambios) ...
    RAYOS.append(Rayo(SOL_POS))

# --- Bucle Principal ---
ejecutando = True
while ejecutando:
    # --- Manejo de Eventos ---
    for evento in pygame.event.get():
        if evento.type == pygame.QUIT:
            ejecutando = False
        # <<< MODIFICADO: Manejador de Pausa con la tecla 'P' >>>
        if evento.type == pygame.KEYDOWN:
            if evento.key == pygame.K_p: # Cambiado de K_SPACE a K_p
                pausado = not pausado
                # Reiniciar el 'ultimo_tiempo' para evitar saltos
                ultimo_tiempo = pygame.time.get_ticks() 

    # --- Lógica de Tiempo y Pausa ---
# ... (código existente sin cambios) ...
    tiempo_actual = pygame.time.get_ticks()
    if not pausado:
        delta_tiempo = tiempo_actual - ultimo_tiempo
        tiempo_animacion += delta_tiempo # Solo avanzar el tiempo si no está en pausa
# ... (código existente sin cambios) ...
    ultimo_tiempo = tiempo_actual

    # --- Dibujo de la Escena ---
    PANTALLA.fill(CELESTE)

    # --- Dibujo de elementos (usando tiempo_animacion) ---
# ... (código existente sin cambios) ...
    dibujar_sol(PANTALLA, SOL_POS, SOL_RADIO, tiempo_animacion)
    dibujar_concentrador(PANTALLA)
    dibujar_motor_stirling(PANTALLA, tiempo_animacion) 
    pygame.draw.circle(PANTALLA, NARANJA_FOCO, FOCO_POS, FOCO_RADIO)

    for rayo in RAYOS:
# ... (código existente sin cambios) ...
        if not pausado:
            rayo.actualizar_animacion() # Actualizar solo si no está en pausa
        rayo.dibujar(PANTALLA) # Dibujar siempre

    # --- Dibujar UI (Etiquetas y Título) ---
    dibujar_etiquetas(PANTALLA)
    
    # Dibujar fondo del título (con transparencia y bordes redondeados)
# ... (código existente sin cambios) ...
    titulo_fondo_surface = pygame.Surface(TITULO_RECT_OUTER.size, pygame.SRCALPHA)
    pygame.draw.rect(titulo_fondo_surface, GRIS_FONDO_TITULO, (0, 0, *TITULO_RECT_OUTER.size), border_radius=15)
    PANTALLA.blit(titulo_fondo_surface, TITULO_RECT_OUTER.topleft)
    PANTALLA.blit(TITULO_SURFACE, TITULO_RECT_INNER) # Dibujar texto del título

    # <<< MODIFICADO: Mostrar texto de estado (Pausa/Activo) con color dinámico >>>
    if pausado:
        PANTALLA.blit(TEXTO_ESTADO_PAUSADO, (20, ALTO - 40))
    else:
        PANTALLA.blit(TEXTO_ESTADO_ACTIVO, (20, ALTO - 40))

    pygame.display.flip()
    RELOJ.tick(FPS)

pygame.quit()
