import numpy as np
import matplotlib.pyplot as plt
from matplotlib.widgets import Slider, Button, RadioButtons
from matplotlib.animation import FuncAnimation
import matplotlib.patches as patches


# --- KONFIGURACJA ---
class SimulationConfig:
    def __init__(self):
        self.e = 1.602e-19
        self.mp = 1.672e-27

        self.particle_type = 'Proton'
        self.q = self.e
        self.m = self.mp

        self.B_cyc = 1.0
        self.V_acc = 15.0
        self.B_out = 0.0

        self.R_cyclotron = 0.45
        self.gap_width = 0.04

        self.tunnel_length = 1.2
        self.tunnel_width = 0.3

        self.dt = 2e-10
        self.max_steps = 100000  # Zwiększyłem lekko liczbę kroków dla pewności

    def set_particle(self, label):
        self.particle_type = label
        if label == 'Proton':
            self.m = self.mp
            self.q = self.e
        elif label == 'Deuteron':
            self.m = 2 * self.mp
            self.q = self.e
        elif label == 'Alfa':
            self.m = 4 * self.mp
            self.q = 2 * self.e


# --- FIZYKA ---
def calculate_trajectory(cfg):
    path_x = [0.0]
    path_y = [0.0]
    velocities = [0.0]

    x, y = 0.0, 0.0
    vx, vy = 1e4, 0.0
    t = 0.0

    omega_c = (cfg.q * cfg.B_cyc) / cfg.m

    in_cyclotron = True
    status = "W_LOCIE"
    collision_dist = 0.0

    tunnel_center_y = cfg.R_cyclotron
    tunnel_half_h = cfg.tunnel_width / 2
    wall_top = tunnel_center_y + tunnel_half_h
    wall_bottom = tunnel_center_y - tunnel_half_h

    for _ in range(cfg.max_steps):
        r = np.sqrt(x ** 2 + y ** 2)

        if in_cyclotron and r > cfg.R_cyclotron and x > 0:
            in_cyclotron = False

        Ex, Bz = 0.0, 0.0

        if in_cyclotron:
            Bz = cfg.B_cyc
            if abs(x) < cfg.gap_width / 2:
                Ex = (cfg.V_acc * 1000.0 / cfg.gap_width) * np.cos(omega_c * t)
        else:
            Bz = cfg.B_out
            Ex = 0.0

            if y > wall_top or y < wall_bottom:
                status = "KOLIZJA"
                collision_dist = x - cfg.R_cyclotron
                if y > wall_top: y = wall_top
                if y < wall_bottom: y = wall_bottom
                path_x.append(x)
                path_y.append(y)
                v_total = np.sqrt(vx ** 2 + vy ** 2)
                velocities.append(v_total)
                break

            if (x - cfg.R_cyclotron) > cfg.tunnel_length:
                status = "WYLOT"
                break

        ax = (cfg.q / cfg.m) * (Ex + vy * Bz)
        ay = (cfg.q / cfg.m) * (0.0 - vx * Bz)

        # Symplektyczny Euler
        vx += ax * cfg.dt
        vy += ay * cfg.dt
        x += vx * cfg.dt
        y += vy * cfg.dt
        t += cfg.dt

        v_total = np.sqrt(vx ** 2 + vy ** 2)

        path_x.append(x)
        path_y.append(y)
        velocities.append(v_total)

    return np.array(path_x), np.array(path_y), np.array(velocities), status, collision_dist, omega_c


# --- GUI ---
cfg = SimulationConfig()

fig, ax = plt.subplots(figsize=(14, 8))
plt.subplots_adjust(left=0.08, bottom=0.25, right=0.95, top=0.92)

# --- GRAFIKA ---
COLOR_ACTIVE = '#FFD700'
COLOR_PASSIVE = '#404040'

dee_left = patches.Wedge((-cfg.gap_width / 2, 0), cfg.R_cyclotron, 90, 270, color=COLOR_PASSIVE, alpha=0.8)
dee_right = patches.Wedge((cfg.gap_width / 2, 0), cfg.R_cyclotron, -90, 90, color=COLOR_PASSIVE, alpha=0.8)
ax.add_patch(dee_left)
ax.add_patch(dee_right)

ax.text(-cfg.R_cyclotron / 2, 0.5, "D1", color='white', ha='center', fontweight='bold')
ax.text(cfg.R_cyclotron / 2, 0.5, "D2", color='white', ha='center', fontweight='bold')

t_start = cfg.R_cyclotron
t_len = cfg.tunnel_length
t_center = cfg.R_cyclotron
t_h = cfg.tunnel_width / 2

tunnel_rect = patches.Rectangle((t_start, t_center - t_h), t_len, 2 * t_h, color='#f0f8ff', alpha=0.5)
ax.add_patch(tunnel_rect)
wall_up = plt.Line2D([t_start, t_start + t_len], [t_center + t_h, t_center + t_h], lw=3, color='black')
wall_down = plt.Line2D([t_start, t_start + t_len], [t_center - t_h, t_center - t_h], lw=3, color='black')
ax.add_line(wall_up)
ax.add_line(wall_down)
ax.text(t_start + t_len / 2, t_center + t_h + 0.05, "TUNEL PRÓŻNIOWY", ha='center', fontsize=9)

traj_line, = ax.plot([], [], 'b-', lw=1.5)
head, = ax.plot([], [], 'bo', ms=7, markeredgecolor='white')
info_text = ax.text(0.5, 0.97, "Gotowy. Wciśnij WYSTRZEL", transform=ax.transAxes, ha='center', fontsize=14,
                    fontweight='bold')
volt_text = ax.text(0.0, -0.55, "Napięcie: 0", ha='center', fontsize=10, color='gray')

# Ramka prędkości w m/s
vel_text = ax.text(0.02, 0.95, "V: 0 m/s", transform=ax.transAxes, fontsize=12, color='darkblue', fontweight='bold')

ax.set_xlim(-0.6, 2.0)
ax.set_ylim(-0.6, 1.2)
ax.set_aspect('equal')
ax.grid(True, alpha=0.2)
ax.set_xlabel("Pozycja X [m]")
ax.set_ylabel("Pozycja Y [m]")

# --- SUWAKI ---
axcolor = 'lightgoldenrodyellow'
ax_Bcyc = plt.axes([0.15, 0.13, 0.25, 0.03], facecolor=axcolor)
s_Bcyc = Slider(ax_Bcyc, 'B Cyklotron [T]', 0.5, 2.0, valinit=cfg.B_cyc)

ax_Vacc = plt.axes([0.15, 0.08, 0.25, 0.03], facecolor=axcolor)
s_Vacc = Slider(ax_Vacc, 'Napięcie [kV]', 5.0, 30.0, valinit=cfg.V_acc)

ax_Bout = plt.axes([0.55, 0.08, 0.25, 0.03], facecolor='#ffcccc')
s_Bout = Slider(ax_Bout, 'B Tunel [T]', -0.5, 0.5, valinit=cfg.B_out)

# --- PRZYCISKI ---
ax_start = plt.axes([0.45, 0.015, 0.10, 0.05])
btn_start = Button(ax_start, 'WYSTRZEL', color='lightgreen', hovercolor='lime')

ax_radio = plt.axes([0.85, 0.05, 0.10, 0.12], facecolor=axcolor)
radio = RadioButtons(ax_radio, ('Proton', 'Deuteron', 'Alfa'))

# --- LOGIKA ---
anim = None


def init_anim():
    traj_line.set_data([], [])
    head.set_data([], [])
    info_text.set_text("")
    dee_left.set_facecolor(COLOR_PASSIVE)
    dee_right.set_facecolor(COLOR_PASSIVE)
    vel_text.set_text("V: 0 m/s")
    return traj_line, head, info_text, dee_left, dee_right, volt_text, vel_text


def update(val=None):
    global anim

    if anim is not None:
        anim.event_source.stop()

    cfg.B_cyc = s_Bcyc.val
    cfg.V_acc = s_Vacc.val
    cfg.B_out = s_Bout.val

    traj_line.set_data([], [])
    head.set_data([], [])
    vel_text.set_text("Obliczam...")
    info_text.set_text("Obliczam trajektorię...")
    info_text.set_color("blue")

    fig.canvas.draw()
    fig.canvas.flush_events()

    xs, ys, vs, status, dist, omega = calculate_trajectory(cfg)

  
    # Bierzemy co 2 punkt (vis_step=2) zamiast co 10.
    # To daje 5x większą rozdzielczość linii (gładkie okręgi).
    vis_step = 2
    xs_vis = xs[::vis_step]
    ys_vis = ys[::vis_step]
    vs_vis = vs[::vis_step]

    if len(xs) > 0:
        xs_vis = np.append(xs_vis, xs[-1])
        ys_vis = np.append(ys_vis, ys[-1])
        vs_vis = np.append(vs_vis, vs[-1])

    # Zwiększamy "skip", żeby animacja nie zwolniła mimo większej liczby punktów
    anim_speed_skip = 25
    frames = range(0, len(xs_vis), anim_speed_skip)

    def animate(i):
        is_last_frame = (i >= len(xs_vis) - anim_speed_skip)

        if is_last_frame:
            traj_line.set_data(xs_vis, ys_vis)
            head.set_data([xs_vis[-1]], [ys_vis[-1]])
            current_v = vs_vis[-1]
        else:
            traj_line.set_data(xs_vis[:i], ys_vis[:i])
            head.set_data([xs_vis[i]], [ys_vis[i]])
            current_v = vs_vis[i]

        # Wyświetlanie prędkości z separatorem tysięcy (spacja) dla czytelności
        vel_text.set_text(f"V: {int(current_v):,} m/s".replace(",", " "))

        real_step_idx = i * vis_step
        current_time = real_step_idx * cfg.dt
        phase = np.cos(omega * current_time)

        if not is_last_frame:
            if phase > 0:
                dee_left.set_facecolor(COLOR_ACTIVE)
                dee_right.set_facecolor(COLOR_PASSIVE)
                dee_left.set_alpha(0.6 + 0.4 * abs(phase))
                volt_text.set_text("D1 (+)  |  D2 (-)")
            else:
                dee_left.set_facecolor(COLOR_PASSIVE)
                dee_right.set_facecolor(COLOR_ACTIVE)
                dee_right.set_alpha(0.6 + 0.4 * abs(phase))
                volt_text.set_text("D1 (-)  |  D2 (+)")
        else:
            dee_left.set_facecolor(COLOR_PASSIVE)
            dee_right.set_facecolor(COLOR_PASSIVE)
            volt_text.set_text("Pole wyłączone")

        if is_last_frame:
            if status == "WYLOT":
                if abs(cfg.B_out) < 0.05:
                    info_text.set_text(f"Sukces! Cząstka wyleciała prosto.")
                    info_text.set_color("green")
                else:
                    info_text.set_text(f"Sukces! Cząstka wyleciała (zakrzywiona).")
                    info_text.set_color("orange")
            elif status == "KOLIZJA":
                info_text.set_text(f"KOLIZJA! Dystans: {dist:.3f} m")
                info_text.set_color("red")
                head.set_color("red")

        return traj_line, head, info_text, dee_left, dee_right, volt_text, vel_text

    anim = FuncAnimation(fig, animate, frames=frames, init_func=init_anim,
                         interval=10, blit=True, repeat=False)

    fig.canvas.draw_idle()


def change_particle(label):
    global anim
    if anim is not None:
        anim.event_source.stop()

    cfg.set_particle(label)
    info_text.set_text(f"Wybrano: {label}")
    vel_text.set_text("V: 0 m/s")
    traj_line.set_data([], [])
    head.set_data([], [])
    fig.canvas.draw_idle()


btn_start.on_clicked(update)
radio.on_clicked(change_particle)

plt.show()
