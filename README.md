import os
import math
from datetime import datetime
import cv2
import numpy as np
import tkinter as tk
from tkinter import ttk, messagebox
from PIL import Image, ImageTk
import ctypes
import mvsdk

_MACH3_IMPORT_ERR = ""
try:
    from mach3_controller import Mach3Controller, HAVE_WIN32 as _CTRL_HAVE_WIN32
    HAVE_MACH3 = True
except Exception as _e:
    HAVE_MACH3 = False
    _CTRL_HAVE_WIN32 = False
    Mach3Controller = None
    _MACH3_IMPORT_ERR = str(_e)


# ============================================================
#  THEME (pastel sáng - tươi, dễ nhìn khi vận hành)
# ============================================================
C_BG       = "#EAF8F4"   # nền tổng mint sáng
C_PANEL    = "#D7F0EA"   # thanh header / panel
C_CARD     = "#FFFFFF"   # card chính
C_CARD2    = "#F1FAF8"   # ô nhập / chip
C_LINE     = "#B9DED6"   # viền pastel
C_ACCENT   = "#30BFA3"   # mint đậm
C_ACCENT2  = "#4C8DDE"   # xanh dương pastel đậm
C_PURPLE   = "#8B6FD6"   # tím pastel
C_WARN     = "#F0A23A"   # cam pastel
C_DANGER   = "#E66B6B"   # đỏ pastel
C_TEXT     = "#24313C"
C_SUB      = "#536471"
C_MUTED    = "#7A8B96"


def apply_theme(root):
    style = ttk.Style(root)
    try:
        style.theme_use("clam")
    except Exception:
        pass

    style.configure(".", background=C_CARD, foreground=C_TEXT,
                    fieldbackground=C_CARD2, font=("Segoe UI", 10), borderwidth=0)

    # Notebook
    style.configure("TNotebook", background=C_BG, borderwidth=0, tabmargins=(8, 6, 8, 0))
    style.configure("TNotebook.Tab", background=C_PANEL, foreground=C_SUB,
                    padding=(24, 11), font=("Segoe UI Semibold", 10), borderwidth=0)
    style.map("TNotebook.Tab",
              background=[("selected", C_CARD)],
              foreground=[("selected", C_ACCENT)])

    # Buttons
    style.configure("TButton", background="#E3F3F0", foreground=C_TEXT,
                    borderwidth=0, padding=9, font=("Segoe UI", 10), relief="flat")
    style.map("TButton", background=[("active", "#D3ECE7"), ("pressed", "#C3E3DC")])
    style.configure("Accent.TButton", background=C_ACCENT, foreground="#FFFFFF",
                    font=("Segoe UI Semibold", 10), padding=10)
    style.map("Accent.TButton", background=[("active", "#43CBB1"), ("pressed", "#249F88")])
    style.configure("Ghost.TButton", background="#F2F7FF", foreground=C_ACCENT2, padding=9)
    style.map("Ghost.TButton", background=[("active", "#E4F0FF")])
    style.configure("Danger.TButton", background="#FFECEC", foreground=C_DANGER, padding=9)
    style.map("Danger.TButton", background=[("active", "#FFDADA")])
    style.configure("Big.TButton", background=C_ACCENT, foreground="#FFFFFF",
                    font=("Segoe UI Semibold", 11), padding=13)
    style.map("Big.TButton", background=[("active", "#43CBB1"), ("pressed", "#249F88")])

    style.configure("TCheckbutton", background=C_CARD, foreground=C_TEXT)
    style.map("TCheckbutton", foreground=[("active", C_ACCENT)])
    style.configure("TRadiobutton", background=C_CARD, foreground=C_TEXT)
    style.map("TRadiobutton", foreground=[("active", C_ACCENT)])

    style.configure("TLabelframe", background=C_CARD, bordercolor=C_LINE,
                    relief="solid", borderwidth=1)
    style.configure("TLabelframe.Label", background=C_CARD, foreground=C_ACCENT,
                    font=("Segoe UI Semibold", 10))
    style.configure("TEntry", fieldbackground=C_CARD2, foreground=C_TEXT,
                    bordercolor=C_LINE, insertcolor=C_TEXT, padding=6)
    style.configure("Horizontal.TScale", background=C_CARD, troughcolor="#DCEFEB")
    style.configure("TScrollbar", background="#DDEDE9", troughcolor=C_BG,
                    bordercolor=C_BG, arrowcolor=C_SUB)
    return style


# ============================================================
#  CAMERA
# ============================================================
class HuatengCamera:
    def __init__(self):
        self.hCamera = 0
        self.pFrameBuffer = None
        self.monoCamera = False
        self.initialized = False

    def open(self):
        try:
            DevList = mvsdk.CameraEnumerateDevice()
            if len(DevList) < 1:
                return False
            DevInfo = DevList[0]
            self.hCamera = mvsdk.CameraInit(DevInfo, -1, -1)
            cap = mvsdk.CameraGetCapability(self.hCamera)
            self.monoCamera = (cap.sIspCapacity.bMonoSensor != 0)
            fmt = mvsdk.CAMERA_MEDIA_TYPE_MONO8 if self.monoCamera else mvsdk.CAMERA_MEDIA_TYPE_BGR8
            mvsdk.CameraSetIspOutFormat(self.hCamera, fmt)
            mvsdk.CameraSetTriggerMode(self.hCamera, 0)
            mvsdk.CameraSetAeState(self.hCamera, 0)
            mvsdk.CameraSetExposureTime(self.hCamera, 30000)
            mvsdk.CameraPlay(self.hCamera)
            size = cap.sResolutionRange.iWidthMax * cap.sResolutionRange.iHeightMax * (1 if self.monoCamera else 3)
            self.pFrameBuffer = mvsdk.CameraAlignMalloc(size, 16)
            self.initialized = True
            return True
        except Exception as e:
            print(f"Loi camera: {e}")
            return False

    def set_exposure(self, us):
        try:
            mvsdk.CameraSetExposureTime(self.hCamera, float(us))
        except Exception:
            pass

    def get_raw_frame(self):
        if not self.initialized:
            return None
        try:
            pRaw, head = mvsdk.CameraGetImageBuffer(self.hCamera, 2000)
            mvsdk.CameraImageProcess(self.hCamera, pRaw, self.pFrameBuffer, head)
            mvsdk.CameraReleaseImageBuffer(self.hCamera, pRaw)
            w, h = head.iWidth, head.iHeight
            if self.monoCamera:
                buf = (ctypes.c_ubyte * (w * h)).from_address(self.pFrameBuffer)
                frame = np.frombuffer(buf, dtype=np.uint8).reshape((h, w))
                frame = cv2.cvtColor(frame, cv2.COLOR_GRAY2BGR)
            else:
                buf = (ctypes.c_ubyte * (w * h * 3)).from_address(self.pFrameBuffer)
                frame = np.frombuffer(buf, dtype=np.uint8).reshape((h, w, 3))
            return frame
        except Exception:
            return None

    def release(self):
        if self.hCamera:
            mvsdk.CameraUnInit(self.hCamera)
        if self.pFrameBuffer:
            mvsdk.CameraAlignFree(self.pFrameBuffer)


def orient_frame(frame, rotation=90, flip_h=False, flip_v=True):
    # CỐ ĐỊNH: Camera luôn xoay 90 độ CW và Lật dọc
    if frame is None:
        return None
    if rotation == 90:
        frame = cv2.rotate(frame, cv2.ROTATE_90_CLOCKWISE)
    elif rotation == 180:
        frame = cv2.rotate(frame, cv2.ROTATE_180)
    elif rotation == 270:
        frame = cv2.rotate(frame, cv2.ROTATE_90_COUNTERCLOCKWISE)
    if flip_h:
        frame = cv2.flip(frame, 1)
    if flip_v:
        frame = cv2.flip(frame, 0)
    return frame


# ============================================================
#  DETECT CONTOUR
# ============================================================
def create_panel_mask(frame):
    blur = cv2.bilateralFilter(frame, 5, 40, 40)
    gray = cv2.cvtColor(blur, cv2.COLOR_BGR2GRAY)
    _, bright = cv2.threshold(gray, 170, 255, cv2.THRESH_BINARY)
    bright = cv2.dilate(bright, np.ones((9, 9), np.uint8), iterations=2)
    _, dark = cv2.threshold(gray, 80, 255, cv2.THRESH_BINARY_INV)
    mask = cv2.bitwise_and(dark, cv2.bitwise_not(bright))
    mask = cv2.morphologyEx(mask, cv2.MORPH_CLOSE, np.ones((11, 11), np.uint8), iterations=2)
    mask = cv2.morphologyEx(mask, cv2.MORPH_OPEN, np.ones((4, 4), np.uint8), iterations=1)
    contours, _ = cv2.findContours(mask, cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)

    kept = []
    for c in contours:
        a = cv2.contourArea(c)
        if a < 3500:
            continue
        kept.append(c)

    if not kept:
        return mask, []

    fm = np.zeros_like(mask)
    cv2.drawContours(fm, kept, -1, 255, -1)
    fm = cv2.erode(fm, np.ones((8, 8), np.uint8), iterations=1)

    def sort_key(c):
        x, y, w, h = cv2.boundingRect(c)
        return (y // 40, x)
    kept.sort(key=sort_key)
    return fm, kept


# ============================================================
#  G-CODE GENERATOR
# ============================================================
class GCodeGenerator:
    def __init__(self, scale_x=None, scale_y=None, tool_diameter_mm=5.0, homography=None):
        self.homography = homography
        self.scale_x = scale_x if scale_x else 1.0
        self.scale_y = scale_y if scale_y else self.scale_x
        self.tool_d = tool_diameter_mm
        self.tool_r = tool_diameter_mm / 2.0
        self.feed_xy = 800
        self.feed_z = 300
        self.travel_feed = 1500
        self.z_safe = 5.0
        self.z_cut = -0.2
        self.spindle_rpm = 12000
        self.zigzag_step = self.tool_d * 0.8
        self.paths = []

    def _apply_H(self, pt):
        H = self.homography
        x, y = float(pt[0]), float(pt[1])
        d = H[2, 0] * x + H[2, 1] * y + H[2, 2]
        if abs(d) < 1e-12:
            d = 1e-12
        X = (H[0, 0] * x + H[0, 1] * y + H[0, 2]) / d
        Y = (H[1, 0] * x + H[1, 1] * y + H[1, 2]) / d
        return X, Y

    def px_to_mm(self, pt, origin_px):
        if self.homography is not None:
            X, Y = self._apply_H(pt)
            return round(X, 3), round(Y, 3)
        
        x_mm = (pt[0] - origin_px[0]) / self.scale_x
        y_mm = -(pt[1] - origin_px[1]) / self.scale_y
        return round(x_mm, 3), round(y_mm, 3)

    def _denoise_contour_px(self, contour_px):
        c = contour_px
        if len(c) >= 3:
            eps = 0.004 * cv2.arcLength(c, True)
            approx = cv2.approxPolyDP(c, eps, True)
            if len(approx) >= 3:
                c = approx
        return c

    def _path_contour(self, contour_mm):
        if len(contour_mm) < 3:
            return []
        path = list(contour_mm)
        path.append(path[0])
        return [path]

    def _path_zigzag(self, contour_mm):
        if len(contour_mm) < 3:
            return []
        poly = np.array(contour_mm, dtype=float)
        y_max = poly[:, 1].max()
        y_min = poly[:, 1].min()
        ys = np.arange(y_max - self.zigzag_step * 0.5, y_min, -self.zigzag_step)
        passes = []
        for y in ys:
            xs = self._scanline_intersections(poly, y)
            if len(xs) < 2:
                continue
            segs = [(xs[i], xs[i + 1]) for i in range(0, len(xs) - 1, 2)]
            yr = round(float(y), 3)
            for a, b in segs:
                a, b = round(float(a), 3), round(float(b), 3)
                if abs(b - a) < 1e-3:
                    continue
                passes.append([(a, yr), (b, yr), (a, yr)])
        return passes

    def _path_yscan(self, contour_mm):
        if len(contour_mm) < 3:
            return []
        poly = np.array(contour_mm, dtype=float)
        x_min = poly[:, 0].min()
        x_max = poly[:, 0].max()
        xs = np.arange(x_min + self.zigzag_step * 0.5, x_max, self.zigzag_step)
        passes = []
        for x in xs:
            ys = self._scanline_intersections_x(poly, x)
            if len(ys) < 2:
                continue
            ys = sorted(ys, reverse=True)
            segs = [(ys[i], ys[i + 1]) for i in range(0, len(ys) - 1, 2)]
            xr = round(float(x), 3)
            for a, b in segs:
                a, b = round(float(a), 3), round(float(b), 3)
                if abs(b - a) < 1e-3:
                    continue
                passes.append([(xr, a), (xr, b), (xr, a)])
        return passes

    @staticmethod
    def _scanline_intersections(poly, y):
        xs = []
        n = len(poly)
        for i in range(n):
            x1, y1 = poly[i]
            x2, y2 = poly[(i + 1) % n]
            if (y1 <= y < y2) or (y2 <= y < y1):
                t = (y - y1) / (y2 - y1)
                xs.append(x1 + t * (x2 - x1))
        return sorted(xs)

    @staticmethod
    def _scanline_intersections_x(poly, x):
        ys = []
        n = len(poly)
        for i in range(n):
            x1, y1 = poly[i]
            x2, y2 = poly[(i + 1) % n]
            if (x1 <= x < x2) or (x2 <= x < x1):
                t = (x - x1) / (x2 - x1)
                ys.append(y1 + t * (y2 - y1))
        return sorted(ys)

    def _paths_for_one(self, contour_px, origin_px, strategy, cut_axis="x"):
        contour_px = self._denoise_contour_px(contour_px)
        contour_mm = [self.px_to_mm(tuple(pp[0]), origin_px) for pp in contour_px]
        if strategy == "contour":
            return self._path_contour(contour_mm)
        if cut_axis == "y":
            return self._path_yscan(contour_mm)
        return self._path_zigzag(contour_mm)

    def generate(self, contours_px, origin_px, strategy="zigzag", cut_axis="x", 
                 swap_xy=False, invert_x=False, invert_y=False):
        if isinstance(contours_px, np.ndarray):
            contours_list = [contours_px]
        else:
            contours_list = list(contours_px)

        all_passes = []
        region_index = []
        for ri, c in enumerate(contours_list):
            ps = self._paths_for_one(c, origin_px, strategy, cut_axis)
            all_passes.extend(ps)
            region_index.extend([ri] * len(ps))
            
        # ÁP DỤNG CÁC PHÉP BIẾN ĐỔI CNC (Xoay/Lật) TÙY CHỌN BỞI NGƯỜI DÙNG
        if swap_xy:
            for path in all_passes:
                for i in range(len(path)):
                    path[i] = (path[i][1], path[i][0])
        if invert_x:
            for path in all_passes:
                for i in range(len(path)):
                    path[i] = (-path[i][0], path[i][1])
        if invert_y:
            for path in all_passes:
                for i in range(len(path)):
                    path[i] = (path[i][0], -path[i][1])
                        
        self.paths = all_passes
        self.region_index = region_index
        self.n_regions = len(contours_list)

        axis_txt = "X (ngang)" if cut_axis == "x" else "Y (doc)"
        g = []
        g.append("; Solar Panel Silicon Removal")
        g.append(f"; Generated: {datetime.now():%Y-%m-%d %H:%M:%S}")
        g.append(f"; Strategy: {strategy} | Tool D={self.tool_d}mm")
        g.append(f"; Cut axis: {axis_txt} | SwapXY: {swap_xy} | InvX: {invert_x} | InvY: {invert_y}")
        if self.homography is not None:
            g.append("; Coord Mode: Homography corrected")
            g.append("; Origin: Goc (0,0) luon dong bo tu diem Homography 1")
        else:
            g.append("; Origin: TOP-LEFT cua phoi (0,0)")
        g.append(f"; Regions: {self.n_regions} | Total passes: {len(all_passes)}")
        g.append("G21")
        g.append("G90")
        g.append("G17")
        g.append(f"G0 Z{self.z_safe:.2f}")
        g.append(f"M3 S{self.spindle_rpm}")
        last_ri = -1
        for path, ri in zip(all_passes, region_index):
            if not path:
                continue
            if ri != last_ri:
                g.append(f"; --- Region {ri + 1}/{self.n_regions} ---")
                last_ri = ri
            x0, y0 = path[0]
            g.append(f"G0 X{x0:.3f} Y{y0:.3f}")
            g.append(f"G1 Z{self.z_cut:.3f} F{self.feed_z}")
            for (x, y) in path[1:]:
                g.append(f"G1 X{x:.3f} Y{y:.3f} F{self.feed_xy}")
            g.append(f"G0 Z{self.z_safe:.2f}")
        g.append("M5")
        g.append(f"G0 Z{self.z_safe:.2f}")
        g.append("G0 X0 Y0")
        g.append("M30")
        return "\n".join(g)


# ============================================================
#  TOOLPATH 3D VIEW
# ============================================================
class ToolPath3DView:
    def __init__(self, canvas):
        self.canvas = canvas
        self.paths = []
        self.z_cut = -0.2
        self.z_safe = 5.0
        self.rot_x = -60.0
        self.rot_z = 35.0
        self.scale = 4.0
        self.cx = 300
        self.cy = 200
        self.ox = 0
        self.oy = 0
        self.last_mouse = None
        canvas.bind("<B1-Motion>", self.on_drag)
        canvas.bind("<Button-1>", self.on_press)
        canvas.bind("<MouseWheel>", self.on_wheel)
        canvas.bind("<Button-4>", lambda e: self.on_wheel(e, 1))
        canvas.bind("<Button-5>", lambda e: self.on_wheel(e, -1))

    def set_paths(self, paths, z_cut, z_safe):
        self.paths = paths
        self.z_cut = z_cut
        self.z_safe = z_safe
        self.auto_fit()
        self.draw()

    def _cw(self):
        return self.canvas.winfo_width() or int(self.canvas.cget("width"))

    def _ch(self):
        return self.canvas.winfo_height() or int(self.canvas.cget("height"))

    def auto_fit(self):
        if not self.paths:
            return
        allpts = [p for path in self.paths for p in path]
        if not allpts:
            return
        xs = [p[0] for p in allpts]
        ys = [p[1] for p in allpts]
        xs.append(0.0)
        ys.append(0.0)
        spanx = max(xs) - min(xs) + 1
        spany = max(ys) - min(ys) + 1
        self.ox = (max(xs) + min(xs)) / 2
        self.oy = (max(ys) + min(ys)) / 2
        w, h = self._cw(), self._ch()
        self.cx, self.cy = w / 2, h / 2
        self.scale = 0.6 * min(w / spanx, h / spany)

    def project(self, x, y, z):
        x -= self.ox
        y -= self.oy
        rz = np.radians(self.rot_z)
        x1 = x * np.cos(rz) - y * np.sin(rz)
        y1 = x * np.sin(rz) + y * np.cos(rz)
        rx = np.radians(self.rot_x)
        y2 = y1 * np.cos(rx) - z * np.sin(rx)
        return self.cx + x1 * self.scale, self.cy - y2 * self.scale

    def draw(self):
        c = self.canvas
        c.delete("all")
        w, h = self._cw(), self._ch()
        if not self.paths:
            c.create_text(w / 2, h / 2,
                          text="◇  Chưa có đường chạy dao\nXuất G-code để hiển thị 3D",
                          fill=C_MUTED, font=("Segoe UI", 11), justify="center")
            return
        self._axes()
        allpts = [p for path in self.paths for p in path]
        xs = [p[0] for p in allpts]
        ys = [p[1] for p in allpts]
        corners = [(min(xs), min(ys)), (max(xs), min(ys)),
                   (max(xs), max(ys)), (min(xs), max(ys))]
        scr = [self.project(px, py, 0) for px, py in corners]
        flat = [v for pt in scr for v in pt]
        c.create_polygon(flat, fill="#F2F8FB", outline=C_LINE)
        
        for path in self.paths:
            if len(path) < 2:
                continue
            pts3d = [self.project(px, py, self.z_cut) for px, py in path]
            for i in range(len(pts3d) - 1):
                c.create_line(pts3d[i][0], pts3d[i][1],
                              pts3d[i + 1][0], pts3d[i + 1][1],
                              fill=C_ACCENT2, width=2)
            c.create_oval(pts3d[0][0]-3, pts3d[0][1]-3,
                          pts3d[0][0]+3, pts3d[0][1]+3, fill=C_ACCENT, outline="")
                          
        for i in range(len(self.paths) - 1):
            if not self.paths[i] or not self.paths[i + 1]:
                continue
            a = self.paths[i][-1]
            b = self.paths[i + 1][0]
            if abs(a[0] - b[0]) < 0.05 and abs(a[1] - b[1]) < 0.05:
                continue
            pa = self.project(a[0], a[1], self.z_safe)
            pb = self.project(b[0], b[1], self.z_safe)
            c.create_line(pa[0], pa[1], pb[0], pb[1],
                          fill="#D49B4A", width=1, dash=(2, 3))

        og = self.project(0, 0, 0)
        c.create_oval(og[0]-5, og[1]-5, og[0]+5, og[1]+5, outline=C_WARN, width=2)
        c.create_text(og[0]+8, og[1]-8, text="GỐC PHOI (0,0)", fill=C_WARN,
                      font=("Consolas", 8, "bold"), anchor="w")

        c.create_text(64, 16, text=f"Passes: {len(self.paths)}",
                      fill=C_SUB, font=("Consolas", 9), anchor="w")
        c.create_text(64, 32,
                      text=f"Phôi X[{min(xs):.0f}..{max(xs):.0f}] Y[{min(ys):.0f}..{max(ys):.0f}] mm",
                      fill=C_ACCENT2, font=("Consolas", 8), anchor="w")
        c.create_text(64, 46, text="Kéo: xoay  ·  Lăn: zoom",
                      fill=C_MUTED, font=("Segoe UI", 8), anchor="w")

    def _axes(self):
        L = 15
        ox = self.project(0, 0, 0)
        for vec, col, lab in [((L, 0, 0), C_DANGER, "X+"),
                              ((0, L, 0), C_ACCENT, "Y+"),
                              ((0, 0, L), C_ACCENT2, "Z+")]:
            p = self.project(*vec)
            self.canvas.create_line(ox[0], ox[1], p[0], p[1], fill=col, width=2)
            self.canvas.create_text(p[0], p[1], text=lab, fill=col, font=("Segoe UI", 9, "bold"))

    def on_press(self, event):
        self.last_mouse = (event.x, event.y)

    def on_drag(self, event):
        if self.last_mouse is None:
            self.last_mouse = (event.x, event.y)
            return
        dx = event.x - self.last_mouse[0]
        dy = event.y - self.last_mouse[1]
        self.rot_z += dx * 0.5
        self.rot_x += dy * 0.5
        self.last_mouse = (event.x, event.y)
        self.draw()

    def on_wheel(self, event, direction=None):
        if direction is None:
            direction = 1 if event.delta > 0 else -1
        self.scale *= 1.1 if direction > 0 else 0.9
        self.draw()


# ============================================================
#  UI HELPERS
# ============================================================
def make_card(parent, title, accent=C_ACCENT):
    outer = tk.Frame(parent, bg=C_LINE)
    inner = tk.Frame(outer, bg=C_CARD)
    inner.pack(fill=tk.BOTH, expand=True, padx=1, pady=1)
    head = tk.Frame(inner, bg=C_CARD)
    head.pack(fill=tk.X, padx=12, pady=(10, 2))
    tk.Frame(head, bg=accent, width=3, height=15).pack(side=tk.LEFT, padx=(0, 8))
    tk.Label(head, text=title, bg=C_CARD, fg=accent,
             font=("Segoe UI Semibold", 9)).pack(side=tk.LEFT)
    body = tk.Frame(inner, bg=C_CARD)
    body.pack(fill=tk.BOTH, expand=True, padx=12, pady=(4, 12))
    return outer, body


def stat_chip(parent, label, value, color):
    f = tk.Frame(parent, bg=C_CARD2)
    tk.Label(f, text=label, bg=C_CARD2, fg=C_MUTED,
             font=("Segoe UI", 8)).pack(anchor="w", padx=10, pady=(8, 0))
    val = tk.Label(f, text=value, bg=C_CARD2, fg=color,
                   font=("Consolas", 15, "bold"))
    val.pack(anchor="w", padx=10, pady=(0, 8))
    return f, val


# ============================================================
#  MAIN APP
# ============================================================
class SolarStationApp:
    DISP_W, DISP_H = 600, 460

    def __init__(self, root):
        self.root = root
        self.root.title("Solar Panel Silicon Removal Station")
        self.root.geometry("1680x940")
        self.root.minsize(1500, 860)
        self.root.configure(bg=C_BG)
        apply_theme(root)

        self.cam = None
        self.running = False
        self.current_frame = None
        self.calib_frame = None

        self.points = []
        self.homography_points = []
        self.homography_matrix = None
        self.pixel_distance = 0
        self.scale_x = None
        self.scale_y = None
        self.calib_axis = "x"

        self.last_contours = []
        self.last_generator = None
        
        # Các biến tuỳ chọn G-code
        self.gcode_strategy = tk.StringVar(value="zigzag")
        self.cut_axis = tk.StringVar(value="x")
        self.swap_xy_var = tk.BooleanVar(value=False)
        self.invert_x_var = tk.BooleanVar(value=False)
        self.invert_y_var = tk.BooleanVar(value=False)

        self.homo_w_mm = tk.DoubleVar(value=83.0)
        self.homo_h_mm = tk.DoubleVar(value=123.0)
        self.use_homography = tk.BooleanVar(value=True)

        self.exposure = tk.IntVar(value=30000)

        self.mode = "live"
        self.active_tab = "operate"

        self.mach = Mach3Controller() if HAVE_MACH3 else None
        self.auto_running = False
        self.cycle_count = 0
        self.settle_sec = tk.DoubleVar(value=1.5)

        # Tham số xuất G-code chỉnh trực tiếp ở tab Vận hành
        self.feed_xy_var = tk.DoubleVar(value=800.0)       # tốc độ chạy dao XY
        self.feed_z_var = tk.DoubleVar(value=300.0)        # tốc độ hạ dao Z
        self.z_safe_var = tk.DoubleVar(value=5.0)          # độ cao an toàn
        self.z_cut_var = tk.DoubleVar(value=-0.2)          # độ sâu cạo
        self.spindle_rpm_var = tk.IntVar(value=12000)      # tốc độ spindle

        # Quay video phục vụ dựng clip báo cáo / capstone
        self.recording = False
        self.video_writer = None
        self.video_path = None
        self.video_fps_var = tk.DoubleVar(value=25.0)
        self.record_overlay_var = tk.BooleanVar(value=True)
        self.record_frame_count = 0

        self._build_ui()

    # ---------------- UI ----------------
    def _build_ui(self):
        # ===== HEADER =====
        header = tk.Frame(self.root, bg=C_PANEL, height=58)
        header.pack(fill=tk.X, side=tk.TOP)
        header.pack_propagate(False)
        logo = tk.Frame(header, bg=C_PANEL)
        logo.pack(side=tk.LEFT, padx=16)
        tk.Label(logo, text="◧", fg=C_ACCENT, bg=C_PANEL,
                 font=("Segoe UI", 20)).pack(side=tk.LEFT, padx=(0, 8))
        title_box = tk.Frame(logo, bg=C_PANEL)
        title_box.pack(side=tk.LEFT)
        tk.Label(title_box, text="SOLAR PANEL STATION", fg=C_TEXT, bg=C_PANEL,
                 font=("Segoe UI Semibold", 13)).pack(anchor="w")
        tk.Label(title_box, text="Silicon Removal · Vision Guided CNC", fg=C_MUTED,
                 bg=C_PANEL, font=("Segoe UI", 8)).pack(anchor="w")

        self.status_pill = tk.Frame(header, bg=C_CARD2)
        self.status_pill.pack(side=tk.RIGHT, padx=16, pady=12)
        self.status_dot = tk.Label(self.status_pill, text="●", fg=C_DANGER, bg=C_CARD2,
                                   font=("Segoe UI", 11))
        self.status_dot.pack(side=tk.LEFT, padx=(10, 4), pady=4)
        self.status_txt = tk.Label(self.status_pill, text="CAMERA OFFLINE", fg=C_SUB,
                                   bg=C_CARD2, font=("Consolas", 10, "bold"))
        self.status_txt.pack(side=tk.LEFT, padx=(0, 12))

        # ===== NOTEBOOK =====
        nb = ttk.Notebook(self.root)
        nb.pack(fill=tk.BOTH, expand=True, padx=8, pady=(4, 8))
        self.tab_operate = tk.Frame(nb, bg=C_BG)
        self.tab_sensor = tk.Frame(nb, bg=C_BG)
        nb.add(self.tab_operate, text="  ▶  VẬN HÀNH  ")
        nb.add(self.tab_sensor, text="  ⚙  HIỆU CHUẨN CẢM BIẾN  ")
        nb.bind("<<NotebookTabChanged>>", self._on_tab_changed)
        self.nb = nb

        self._build_operate_tab()
        self._build_sensor_tab()

    # ---------- TAB 1: OPERATE ----------
    def _build_operate_tab(self):
        t = self.tab_operate

        right_host = tk.Frame(t, bg=C_BG, width=430)
        right_host.pack(side=tk.RIGHT, fill=tk.Y, padx=(5, 8), pady=8)
        
        lm = tk.Frame(t, bg=C_BG)
        lm.pack(side=tk.LEFT, fill=tk.BOTH, expand=True)
        lm.columnconfigure(0, weight=1, uniform="c")
        lm.columnconfigure(1, weight=1, uniform="c")
        lm.rowconfigure(0, weight=1)

        left = tk.Frame(lm, bg=C_BG)
        left.grid(row=0, column=0, sticky="nsew", padx=(8, 5), pady=8)
        cam_card, cam_body = make_card(left, "CAMERA LIVE · DETECT · AUTO ĐO", C_ACCENT)
        cam_card.pack(fill=tk.BOTH, expand=True)
        self.canvas = tk.Canvas(cam_body, height=self.DISP_H,
                                bg="#F7FBFF", highlightthickness=0)
        self.canvas.pack(fill=tk.BOTH, expand=True, pady=(2, 8))
        self.canvas.bind("<Button-1>", self.on_canvas_click)

        chips = tk.Frame(cam_body, bg=C_CARD)
        chips.pack(fill=tk.X)
        c1, self.lbl_contour = stat_chip(chips, "PERIMETER (mm)", "--", C_ACCENT2)
        c2, self.lbl_bbox = stat_chip(chips, "KÍCH THƯỚC W × H (mm)", "-- × --", C_PURPLE)
        c3, self.lbl_passes = stat_chip(chips, "SỐ PASS DAO", "--", C_WARN)
        c1.pack(side=tk.LEFT, fill=tk.X, expand=True, padx=(0, 4))
        c2.pack(side=tk.LEFT, fill=tk.X, expand=True, padx=4)
        c3.pack(side=tk.LEFT, fill=tk.X, expand=True, padx=(4, 0))

        mid = tk.Frame(lm, bg=C_BG)
        mid.grid(row=0, column=1, sticky="nsew", padx=5, pady=8)
        v3d_card, v3d_body = make_card(mid, "ĐƯỜNG CHẠY DAO 3D", C_ACCENT2)
        v3d_card.pack(fill=tk.X, pady=(0, 6))
        self.canvas3d = tk.Canvas(v3d_body, bg="#F4FAFF", highlightthickness=0, height=300)
        self.canvas3d.pack(fill=tk.X)
        self.view3d = ToolPath3DView(self.canvas3d)
        self.root.after(200, self.view3d.draw)

        g_card, g_body = make_card(mid, "NỘI DUNG G-CODE", C_WARN)
        g_card.pack(fill=tk.BOTH, expand=True)

        gt_wrap = tk.Frame(g_body, bg=C_CARD)
        gt_wrap.pack(fill=tk.BOTH, expand=True)
        gt_yscroll = ttk.Scrollbar(gt_wrap, orient="vertical")
        gt_xscroll = ttk.Scrollbar(gt_wrap, orient="horizontal")
        self.gcode_text = tk.Text(gt_wrap, bg="#FBFEFF", fg="#236B5F",
                                  insertbackground="white", font=("Consolas", 9),
                                  wrap="none", relief="flat", borderwidth=0,
                                  width=40, height=10, 
                                  yscrollcommand=gt_yscroll.set,
                                  xscrollcommand=gt_xscroll.set)
        gt_yscroll.config(command=self.gcode_text.yview)
        gt_xscroll.config(command=self.gcode_text.xview)
        self.gcode_text.grid(row=0, column=0, sticky="nsew")
        gt_yscroll.grid(row=0, column=1, sticky="ns")
        gt_xscroll.grid(row=1, column=0, sticky="ew")
        gt_wrap.rowconfigure(0, weight=1)
        gt_wrap.columnconfigure(0, weight=1)

        rsc = tk.Canvas(right_host, bg=C_BG, highlightthickness=0)
        rsb = ttk.Scrollbar(right_host, orient="vertical", command=rsc.yview)
        right = tk.Frame(rsc, bg=C_BG)
        right.bind("<Configure>", lambda e: rsc.configure(scrollregion=rsc.bbox("all")))
        rwin = rsc.create_window((0, 0), window=right, anchor="nw")
        rsc.bind("<Configure>", lambda e: rsc.itemconfig(rwin, width=e.width))
        rsc.configure(yscrollcommand=rsb.set)
        rsc.pack(side="left", fill="both", expand=True)
        rsb.pack(side="right", fill="y")

        def _rwheel(e):
            d = -1 if (getattr(e, "delta", 0) > 0 or getattr(e, "num", 0) == 4) else 1
            rsc.yview_scroll(d, "units")
        for w in (rsc, right):
            w.bind("<MouseWheel>", _rwheel)
            w.bind("<Button-4>", _rwheel)
            w.bind("<Button-5>", _rwheel)

        cam_ctrl, cam_ctrl_b = make_card(right, "ĐIỀU KHIỂN CAMERA", C_ACCENT)
        cam_ctrl.pack(fill=tk.X)
        ttk.Button(cam_ctrl_b, text="▶  START", style="Accent.TButton",
                   command=self.start_camera).pack(fill=tk.X, pady=(0, 4))
        ttk.Button(cam_ctrl_b, text="■  STOP", style="Ghost.TButton",
                   command=self.stop_camera).pack(fill=tk.X)
        self.detect_on = tk.BooleanVar(value=True)
        ttk.Checkbutton(cam_ctrl_b, text="Bật Detect Pin",
                        variable=self.detect_on).pack(anchor="w", pady=(8, 0))

        rec_card, rec_b = make_card(right, "QUAY VIDEO THỰC NGHIỆM", C_PURPLE)
        rec_card.pack(fill=tk.X, pady=(8, 0))
        tk.Label(rec_b, text="Ghi lại camera live để dựng video báo cáo/capstone.",
                 bg=C_CARD, fg=C_MUTED, font=("Segoe UI", 8), wraplength=340,
                 justify="left").pack(anchor="w", pady=(0, 4))
        rec_row = tk.Frame(rec_b, bg=C_CARD)
        rec_row.pack(fill=tk.X, pady=(2, 4))
        ttk.Button(rec_row, text="●  REC", style="Accent.TButton",
                   command=self.start_recording).pack(side=tk.LEFT, fill=tk.X, expand=True, padx=(0, 4))
        ttk.Button(rec_row, text="■  STOP REC", style="Danger.TButton",
                   command=self.stop_recording).pack(side=tk.LEFT, fill=tk.X, expand=True, padx=(4, 0))

        rec_opt = tk.Frame(rec_b, bg=C_CARD)
        rec_opt.pack(fill=tk.X, pady=(2, 2))
        tk.Label(rec_opt, text="FPS:", bg=C_CARD, fg=C_SUB,
                 font=("Segoe UI", 8)).pack(side=tk.LEFT)
        ttk.Entry(rec_opt, width=6, textvariable=self.video_fps_var).pack(side=tk.LEFT, padx=(4, 10))
        ttk.Checkbutton(rec_opt, text="Ghi kèm contour/text",
                        variable=self.record_overlay_var).pack(side=tk.LEFT)

        self.lbl_record = tk.Label(rec_b, text="Video: chưa quay", bg=C_CARD, fg=C_MUTED,
                                   font=("Consolas", 9))
        self.lbl_record.pack(anchor="w", pady=(3, 0))

        g_ctrl, g_ctrl_b = make_card(right, "XUẤT G-CODE", C_WARN)
        g_ctrl.pack(fill=tk.X, pady=(8, 0))

        for txt, val, sub in [("Zigzag – phủ vùng", "zigzag", "Ăn 2 mặt, bám biên"),
                              ("Contour – theo viền", "contour", "Chạy đúng tâm theo biên gốc")]:
            row = tk.Frame(g_ctrl_b, bg=C_CARD)
            row.pack(fill=tk.X, pady=2)
            ttk.Radiobutton(row, text=txt, value=val,
                            variable=self.gcode_strategy).pack(anchor="w")
            tk.Label(row, text="     " + sub, bg=C_CARD, fg=C_MUTED,
                     font=("Segoe UI", 8)).pack(anchor="w")

        tk.Frame(g_ctrl_b, bg=C_LINE, height=1).pack(fill=tk.X, pady=6)
        tk.Label(g_ctrl_b, text="PHƯƠNG CẠO", bg=C_CARD, fg=C_SUB,
                 font=("Segoe UI Semibold", 8)).pack(anchor="w")
        rowax = tk.Frame(g_ctrl_b, bg=C_CARD)
        rowax.pack(fill=tk.X, pady=2)
        ttk.Radiobutton(rowax, text="Ngang (trục X)", value="x",
                        variable=self.cut_axis).pack(side=tk.LEFT, padx=(0, 14))
        ttk.Radiobutton(rowax, text="Dọc (trục Y)", value="y",
                        variable=self.cut_axis).pack(side=tk.LEFT)

        tk.Frame(g_ctrl_b, bg=C_LINE, height=1).pack(fill=tk.X, pady=6)
        
        # BẢNG CÔNG CỤ CĂN CHỈNH TRỤC MÁY MỚI (TỐI ƯU 100%)
        tk.Label(g_ctrl_b, text="CĂN CHỈNH G-CODE VỚI MÁY CNC", bg=C_CARD, fg=C_SUB,
                 font=("Segoe UI Semibold", 8)).pack(anchor="w")
        row_align = tk.Frame(g_ctrl_b, bg=C_CARD)
        row_align.pack(fill=tk.X, pady=4)
        ttk.Checkbutton(row_align, text="Đảo X/Y (Xoay 90°)", variable=self.swap_xy_var).pack(side=tk.LEFT, padx=(0, 8))
        ttk.Checkbutton(row_align, text="Lật trục X", variable=self.invert_x_var).pack(side=tk.LEFT, padx=(0, 8))
        ttk.Checkbutton(row_align, text="Lật trục Y", variable=self.invert_y_var).pack(side=tk.LEFT)
        
        tk.Label(g_ctrl_b, text="* Mẹo: Nếu dao chạy ngược lên trên phôi, hãy thử tick [Lật trục Y].", 
                 bg=C_CARD, fg=C_MUTED, font=("Segoe UI", 8)).pack(anchor="w", pady=(2, 6))

        tk.Frame(g_ctrl_b, bg=C_LINE, height=1).pack(fill=tk.X, pady=6)
        tk.Label(g_ctrl_b, text="THAM SỐ CHẠY DAO", bg=C_CARD, fg=C_SUB,
                 font=("Segoe UI Semibold", 8)).pack(anchor="w")

        params = tk.Frame(g_ctrl_b, bg=C_CARD)
        params.pack(fill=tk.X, pady=(4, 2))
        params.columnconfigure(1, weight=1)
        params.columnconfigure(3, weight=1)

        def add_param(row, col, label, var, suffix):
            box = tk.Frame(params, bg=C_CARD)
            box.grid(row=row, column=col, columnspan=2, sticky="ew", padx=(0, 6), pady=3)
            tk.Label(box, text=label, bg=C_CARD, fg=C_MUTED,
                     font=("Segoe UI", 8)).pack(anchor="w")
            inner = tk.Frame(box, bg=C_CARD)
            inner.pack(fill=tk.X)
            ttk.Entry(inner, textvariable=var, width=9).pack(side=tk.LEFT, fill=tk.X, expand=True)
            tk.Label(inner, text=suffix, bg=C_CARD, fg=C_SUB,
                     font=("Segoe UI", 8)).pack(side=tk.LEFT, padx=(4, 0))

        add_param(0, 0, "Feed XY", self.feed_xy_var, "mm/min")
        add_param(0, 2, "Feed Z", self.feed_z_var, "mm/min")
        add_param(1, 0, "Z an toàn", self.z_safe_var, "mm")
        add_param(1, 2, "Z cạo", self.z_cut_var, "mm")
        add_param(2, 0, "Spindle", self.spindle_rpm_var, "rpm")

        tk.Label(g_ctrl_b, text="Z an toàn nên là số dương. Z cạo thường là số âm, ví dụ -0.2.",
                 bg=C_CARD, fg=C_MUTED, font=("Segoe UI", 8), wraplength=360,
                 justify="left").pack(anchor="w", pady=(2, 6))

        info = tk.Frame(g_ctrl_b, bg=C_CARD)
        info.pack(fill=tk.X)
        for k, v in [("Dao", "Ø5 mm"), ("Gốc G-code", "Góc trên-trái (0,0)")]:
            r = tk.Frame(info, bg=C_CARD)
            r.pack(fill=tk.X, pady=1)
            tk.Label(r, text=k, bg=C_CARD, fg=C_MUTED, font=("Segoe UI", 8)).pack(side=tk.LEFT)
            tk.Label(r, text=v, bg=C_CARD, fg=C_SUB, font=("Segoe UI", 9)).pack(side=tk.RIGHT)
            
        ttk.Button(g_ctrl_b, text="⚙  XUẤT G-CODE + 3D", style="Accent.TButton",
                   command=self.export_gcode).pack(fill=tk.X, pady=(10, 2))
        self.lbl_gcode = tk.Label(g_ctrl_b, text="Chưa xuất G-code", bg=C_CARD, fg=C_MUTED,
                                  font=("Segoe UI", 8))
        self.lbl_gcode.pack()

        st_card, st_b = make_card(right, "TRẠNG THÁI HIỆU CHUẨN", C_PURPLE)
        st_card.pack(fill=tk.X, pady=(8, 0))
        self.lbl_calib_state = tk.Label(st_b, text="✕  CHƯA HIỆU CHUẨN",
                                        bg=C_CARD, fg=C_WARN, font=("Segoe UI Semibold", 10))
        self.lbl_calib_state.pack(anchor="w")
        tk.Label(st_b, text="Mở tab Hiệu chuẩn cảm biến để cấu hình tỉ lệ px → mm",
                 bg=C_CARD, fg=C_MUTED, font=("Segoe UI", 8), wraplength=330,
                 justify="left").pack(anchor="w", pady=(2, 0))

        m_card, m_b = make_card(right, "MACH3 · TỰ ĐỘNG", C_ACCENT2)
        m_card.pack(fill=tk.X, pady=(8, 0))
        row_conn = tk.Frame(m_b, bg=C_CARD)
        row_conn.pack(fill=tk.X)
        ttk.Button(row_conn, text="Kết nối Mach3", style="Ghost.TButton",
                   command=self.connect_mach3).pack(side=tk.LEFT, fill=tk.X, expand=True)
        self.lbl_mach = tk.Label(m_b, text="Mach3:  chưa kết nối", bg=C_CARD, fg=C_MUTED,
                                 font=("Consolas", 9))
        self.lbl_mach.pack(anchor="w", pady=(4, 2))

        row_set = tk.Frame(m_b, bg=C_CARD)
        row_set.pack(fill=tk.X, pady=2)
        tk.Label(row_set, text="Chờ ổn định (s):", bg=C_CARD, fg=C_SUB,
                 font=("Segoe UI", 8)).pack(side=tk.LEFT)
        ttk.Entry(row_set, width=6, textvariable=self.settle_sec).pack(side=tk.LEFT, padx=6)

        tk.Frame(m_b, bg=C_LINE, height=1).pack(fill=tk.X, pady=6)
        self.btn_auto = ttk.Button(m_b, text="▶▶  BẮT ĐẦU TỰ ĐỘNG", style="Accent.TButton",
                                   command=self.toggle_auto)
        self.btn_auto.pack(fill=tk.X, pady=(0, 3))
        ttk.Button(m_b, text="⏸  DỪNG KHẨN", style="Danger.TButton",
                   command=self.emergency_hold).pack(fill=tk.X)
        self.lbl_auto = tk.Label(m_b, text="Chu trình: 0  ·  trạng thái: nghỉ",
                                 bg=C_CARD, fg=C_SUB, font=("Consolas", 9))
        self.lbl_auto.pack(anchor="w", pady=(4, 0))

        ttk.Button(right, text="↺   RESET TẤT CẢ", style="Danger.TButton",
                   command=self.reset_all).pack(fill=tk.X, pady=(8, 4))

    # ---------- TAB 2: SENSOR ----------
    def _build_sensor_tab(self):
        t = self.tab_sensor

        # Preview hiệu chuẩn được phóng to như tab gia công.
        left = tk.Frame(t, bg=C_BG)
        left.pack(side=tk.LEFT, fill=tk.BOTH, expand=True, padx=(10, 6), pady=10)
        prev_card, prev_b = make_card(left, "CAMERA PREVIEW HIỆU CHUẨN · PHÓNG TO", C_ACCENT2)
        prev_card.pack(fill=tk.BOTH, expand=True)
        self.sensor_canvas = tk.Canvas(prev_b, height=self.DISP_H,
                                       bg="#F7FBFF", highlightthickness=0)
        self.sensor_canvas.pack(fill=tk.BOTH, expand=True, pady=(2, 8))
        self.sensor_canvas.bind("<Button-1>", self.on_sensor_click)
        tk.Label(prev_b,
                 text="Click trực tiếp trên ảnh lớn để đo 2 điểm, set Homography hoặc kiểm tra kích thước thực tế.",
                 bg=C_CARD, fg=C_MUTED, font=("Segoe UI", 10)).pack(anchor="w")

        # Cột điều khiển to hơn, dễ thao tác hơn.
        right_wrap = tk.Frame(t, bg=C_BG, width=560)
        right_wrap.pack(side=tk.RIGHT, fill=tk.Y, padx=(6, 10), pady=10)
        right_wrap.pack_propagate(False)
        sc = tk.Canvas(right_wrap, bg=C_BG, highlightthickness=0, width=540)
        sb = ttk.Scrollbar(right_wrap, orient="vertical", command=sc.yview)
        right = tk.Frame(sc, bg=C_BG)
        right.bind("<Configure>", lambda e: sc.configure(scrollregion=sc.bbox("all")))
        rwin = sc.create_window((0, 0), window=right, anchor="nw", width=520)
        sc.bind("<Configure>", lambda e: sc.itemconfig(rwin, width=e.width - 18))
        sc.configure(yscrollcommand=sb.set)
        sc.pack(side="left", fill="both", expand=True)
        sb.pack(side="right", fill="y")

        def _wheel(e):
            delta = -1 if (getattr(e, "delta", 0) > 0 or getattr(e, "num", 0) == 4) else 1
            sc.yview_scroll(delta, "units")
        for w in (sc, right):
            w.bind("<MouseWheel>", _wheel)
            w.bind("<Button-4>", _wheel)
            w.bind("<Button-5>", _wheel)
        self._sensor_scroll = sc
        self._sensor_wheel = _wheel

        e_card, e_b = make_card(right, "PHƠI SÁNG CAMERA", C_ACCENT2)
        e_card.pack(fill=tk.X, pady=(0, 10))
        self.lbl_exp = tk.Label(e_b, text=f"{self.exposure.get()} µs", bg=C_CARD,
                                fg=C_ACCENT2, font=("Consolas", 17, "bold"))
        self.lbl_exp.pack(anchor="e")
        ttk.Scale(e_b, from_=1000, to=100000, orient="horizontal",
                  variable=self.exposure, command=self._on_exposure).pack(fill=tk.X, pady=8)
        tk.Label(e_b, text="Giảm exposure nếu ảnh bị chói; tăng exposure nếu vùng pin quá tối.",
                 bg=C_CARD, fg=C_MUTED, font=("Segoe UI", 9)).pack(anchor="w")

        c_card, c_b = make_card(right, "HIỆU CHUẨN px → mm", C_WARN)
        c_card.pack(fill=tk.X, pady=(0, 10))
        tk.Label(c_b, text="1) Bấm đo X/Y  →  2) Click 2 điểm trên preview lớn  →  3) Nhập mm thực  →  4) Lưu tỉ lệ.",
                 bg=C_CARD, fg=C_MUTED, font=("Segoe UI", 9), wraplength=470,
                 justify="left").pack(anchor="w")
        rowcap = tk.Frame(c_b, bg=C_CARD)
        rowcap.pack(fill=tk.X, pady=8)
        ttk.Button(rowcap, text="①  ĐO NGANG X", style="Big.TButton",
                   command=lambda: self.capture_for_measurement("x")).pack(
                       side=tk.LEFT, fill=tk.X, expand=True, padx=(0, 5))
        ttk.Button(rowcap, text="①  ĐO DỌC Y", style="Big.TButton",
                   command=lambda: self.capture_for_measurement("y")).pack(
                       side=tk.LEFT, fill=tk.X, expand=True, padx=(5, 0))
        self.lbl_pixel = tk.Label(c_b, text="Pixel:  --  px", bg=C_CARD,
                                  fg=C_ACCENT2, font=("Consolas", 16, "bold"))
        self.lbl_pixel.pack(anchor="w", pady=4)
        row = tk.Frame(c_b, bg=C_CARD)
        row.pack(fill=tk.X, pady=6)
        tk.Label(row, text="②  Khoảng cách thực (mm):", bg=C_CARD, fg=C_TEXT,
                 font=("Segoe UI Semibold", 11)).pack(side=tk.LEFT)
        self.entry_mm = ttk.Entry(row, width=12, font=("Segoe UI", 14))
        self.entry_mm.pack(side=tk.LEFT, padx=10, ipady=4)
        ttk.Button(c_b, text="③  LƯU TỈ LỆ TRỤC VỪA ĐO", style="Big.TButton",
                   command=self.calculate_ratio).pack(fill=tk.X, pady=8)
        self.lbl_ratio = tk.Label(c_b, text="X: --   Y: --  px/mm", bg=C_CARD,
                                  fg=C_WARN, font=("Consolas", 16, "bold"))
        self.lbl_ratio.pack(anchor="w", pady=4)

        h_card, h_b = make_card(right, "HOMOGRAPHY → TOẠ ĐỘ MÁY", C_PURPLE)
        h_card.pack(fill=tk.X, pady=(0, 10))
        tk.Label(h_b,
                 text="Click 4 góc khung theo vùng làm việc. Gốc G-code tự khớp góc trên-trái, Y chạy xuống theo chiều âm.",
                 bg=C_CARD, fg=C_MUTED, font=("Segoe UI", 9), wraplength=470,
                 justify="left").pack(anchor="w")
        rowwh = tk.Frame(h_b, bg=C_CARD)
        rowwh.pack(fill=tk.X, pady=8)
        tk.Label(rowwh, text="Rộng X (mm):", bg=C_CARD, fg=C_TEXT,
                 font=("Segoe UI Semibold", 10)).pack(side=tk.LEFT)
        ttk.Entry(rowwh, width=8, textvariable=self.homo_w_mm,
                  font=("Segoe UI", 13)).pack(side=tk.LEFT, padx=(6, 16), ipady=3)
        tk.Label(rowwh, text="Cao Y (mm):", bg=C_CARD, fg=C_TEXT,
                 font=("Segoe UI Semibold", 10)).pack(side=tk.LEFT)
        ttk.Entry(rowwh, width=8, textvariable=self.homo_h_mm,
                  font=("Segoe UI", 13)).pack(side=tk.LEFT, padx=6, ipady=3)
        ttk.Button(h_b, text="SET HOMOGRAPHY 4 ĐIỂM", style="Big.TButton",
                   command=self.start_homography_mode).pack(fill=tk.X, pady=6)
        self.homo_label = tk.Label(h_b, text="Homography:  chưa setup", bg=C_CARD, fg=C_MUTED,
                                   font=("Consolas", 12, "bold"))
        self.homo_label.pack(anchor="w", pady=4)
        ttk.Checkbutton(h_b, text="Dùng Homography khi xuất G-code",
                        variable=self.use_homography).pack(anchor="w", pady=(2, 6))
        tk.Frame(h_b, bg=C_LINE, height=1).pack(fill=tk.X, pady=6)
        ttk.Button(h_b, text="KIỂM TRA THỰC TẾ - CLICK 2 ĐIỂM", style="Big.TButton",
                   command=self.start_verify_mode).pack(fill=tk.X, pady=6)
        self.lbl_verify = tk.Label(h_b, text="Real Distance:  --  mm", bg=C_CARD,
                                   fg=C_ACCENT, font=("Consolas", 16, "bold"))
        self.lbl_verify.pack(anchor="w", pady=4)

    def _on_exposure(self, _v):
        self.lbl_exp.config(text=f"{self.exposure.get()} µs")
        if self.cam and self.running:
            self.cam.set_exposure(self.exposure.get())

    def _on_tab_changed(self, _e):
        idx = self.nb.index(self.nb.select())
        self.active_tab = "operate" if idx == 0 else "sensor"

    # ---------------- Video recording ----------------
    def start_recording(self):
        if self.recording:
            return
        if self.current_frame is None:
            messagebox.showwarning("Cảnh báo", "Hãy Start Camera trước khi quay video!")
            return
        try:
            fps = float(self.video_fps_var.get())
            if fps <= 0:
                raise ValueError
        except Exception:
            messagebox.showerror("Lỗi", "FPS phải là số dương, ví dụ 25 hoặc 30.")
            return

        h, w = self.current_frame.shape[:2]
        # Một số codec yêu cầu kích thước chẵn. Nếu lẻ thì resize xuống số chẵn gần nhất.
        w_even = w - (w % 2)
        h_even = h - (h % 2)
        if w_even <= 0 or h_even <= 0:
            messagebox.showerror("Lỗi", "Kích thước frame camera không hợp lệ.")
            return

        out_dir = os.path.join(os.getcwd(), "recordings")
        os.makedirs(out_dir, exist_ok=True)
        self.video_path = os.path.join(out_dir, f"solar_run_{datetime.now():%Y%m%d_%H%M%S}.mp4")

        fourcc = cv2.VideoWriter_fourcc(*"mp4v")
        writer = cv2.VideoWriter(self.video_path, fourcc, fps, (w_even, h_even))
        if not writer.isOpened():
            # Fallback sang AVI nếu máy không hỗ trợ mp4v.
            self.video_path = os.path.join(out_dir, f"solar_run_{datetime.now():%Y%m%d_%H%M%S}.avi")
            fourcc = cv2.VideoWriter_fourcc(*"XVID")
            writer = cv2.VideoWriter(self.video_path, fourcc, fps, (w_even, h_even))

        if not writer.isOpened():
            messagebox.showerror("Lỗi", "Không tạo được file video. Hãy kiểm tra quyền ghi thư mục chương trình.")
            return

        self.video_writer = writer
        self.recording = True
        self.record_frame_size = (w_even, h_even)
        self.record_frame_count = 0
        self.lbl_record.config(text=f"● Đang quay: {os.path.basename(self.video_path)}", fg=C_DANGER)

    def stop_recording(self):
        if self.video_writer is not None:
            try:
                self.video_writer.release()
            except Exception:
                pass
        was_recording = self.recording
        self.video_writer = None
        self.recording = False
        if hasattr(self, "lbl_record"):
            if was_recording and self.video_path:
                self.lbl_record.config(
                    text=f"✓ Đã lưu: {os.path.basename(self.video_path)} ({self.record_frame_count} frame)",
                    fg=C_ACCENT)
            else:
                self.lbl_record.config(text="Video: chưa quay", fg=C_MUTED)

    def _record_frame(self, frame_bgr):
        if not self.recording or self.video_writer is None or frame_bgr is None:
            return
        try:
            w_even, h_even = self.record_frame_size
            frame = frame_bgr
            if frame.shape[1] != w_even or frame.shape[0] != h_even:
                frame = cv2.resize(frame, (w_even, h_even))
            self.video_writer.write(frame)
            self.record_frame_count += 1
            if self.record_frame_count % 25 == 0 and hasattr(self, "lbl_record"):
                sec = self.record_frame_count / max(float(self.video_fps_var.get()), 1.0)
                self.lbl_record.config(text=f"● Đang quay: {sec:.1f}s · {self.record_frame_count} frame", fg=C_DANGER)
        except Exception as e:
            self.stop_recording()
            messagebox.showerror("Lỗi quay video", f"Đã dừng quay do lỗi ghi frame:\n{e}")

    # ---------------- Camera ----------------
    def start_camera(self):
        if self.running:
            return
        self.cam = HuatengCamera()
        if not self.cam.open():
            messagebox.showerror("Lỗi", "Không mở được camera!")
            return
        self.cam.set_exposure(self.exposure.get())
        self.running = True
        self.status_dot.config(fg=C_ACCENT)
        self.status_txt.config(text="CAMERA LIVE", fg=C_ACCENT)
        self.update_loop()

    def stop_camera(self):
        self.stop_recording()
        self.running = False
        if self.cam:
            self.cam.release()
        self.status_dot.config(fg=C_DANGER)
        self.status_txt.config(text="CAMERA OFFLINE", fg=C_SUB)
        self.canvas.delete("all")
        self.sensor_canvas.delete("all")

    def update_loop(self):
        if not self.running or not self.cam:
            return
        raw = self.cam.get_raw_frame()
        if raw is not None:
            # Cố định quay 90 độ CW và lật dọc
            frame = orient_frame(raw, 90, False, True)
            self.current_frame = frame.copy()
            display = frame.copy()

            if self.detect_on.get():
                mask, contours = create_panel_mask(frame)
                self.last_contours = contours
                if contours:
                    cv2.drawContours(display, contours, -1, (0, 255, 0), 2)
                    for i, c in enumerate(contours):
                        x, y, w, h = cv2.boundingRect(c)
                        cv2.putText(display, f"#{i+1}", (x + 4, y + 22),
                                    cv2.FONT_HERSHEY_SIMPLEX, 0.7, (0, 255, 255), 2)
                    self.auto_measure_contours(contours, display)

            if self.mode == "homography" and self.homography_points:
                for i, pt in enumerate(self.homography_points):
                    cv2.circle(display, pt, 8, (255, 0, 255), -1)
                    cv2.putText(display, f"H{i+1}", (pt[0]+10, pt[1]-10),
                                cv2.FONT_HERSHEY_SIMPLEX, 0.7, (255, 0, 255), 2)
                if len(self.homography_points) >= 2:
                    cv2.polylines(display, [np.array(self.homography_points)], False, (0, 255, 255), 2)

            if self.recording:
                rec_frame = display if self.record_overlay_var.get() else frame
                self._record_frame(rec_frame)

            if self.active_tab == "operate":
                self._render(self.canvas, display)
            else:
                self._render(self.sensor_canvas, display)
        if self.running:
            self.root.after(35, self.update_loop)

    def _render(self, canvas, frame):
        cw = canvas.winfo_width() or self.DISP_W
        ch = canvas.winfo_height() or self.DISP_H
        if cw < 10 or ch < 10:
            cw, ch = self.DISP_W, self.DISP_H
        fh, fw = frame.shape[:2]
        scale = min(cw / fw, ch / fh)
        dw, dh = max(1, int(fw * scale)), max(1, int(fh * scale))
        rgb = cv2.cvtColor(frame, cv2.COLOR_BGR2RGB)
        img = Image.fromarray(rgb).resize((dw, dh))
        tkimg = ImageTk.PhotoImage(img)
        canvas._imgref = tkimg
        canvas._disp_info = (dw, dh, (cw - dw) // 2, (ch - dh) // 2)
        canvas.delete("all")
        canvas.create_image((cw - dw) // 2, (ch - dh) // 2, anchor=tk.NW, image=tkimg)

    # ---------------- Click ----------------
    def _canvas_to_frame(self, event):
        if self.current_frame is None:
            return None
        canvas = event.widget
        info = getattr(canvas, "_disp_info", None)
        fh, fw = self.current_frame.shape[:2]
        if info:
            dw, dh, ox, oy = info
            x = (event.x - ox) * fw / dw
            y = (event.y - oy) * fh / dh
        else:
            x = event.x * fw / self.DISP_W
            y = event.y * fh / self.DISP_H
        return int(max(0, min(fw - 1, x))), int(max(0, min(fh - 1, y)))

    def on_canvas_click(self, event):
        self._handle_click(self._canvas_to_frame(event))

    def on_sensor_click(self, event):
        self._handle_click(self._canvas_to_frame(event))

    def _handle_click(self, pt):
        if pt is None:
            return
        x, y = pt
        if self.mode == "homography" and len(self.homography_points) < 4:
            self.homography_points.append((x, y))
            if len(self.homography_points) == 4:
                self.finish_homography()
            return
        if self.mode == "measurement" and self.calib_frame is not None:
            self.points.append((x, y))
            if len(self.points) == 2:
                p0, p1 = self.points
                if self.calib_axis == "x":
                    self.pixel_distance = abs(p1[0] - p0[0])
                else:
                    self.pixel_distance = abs(p1[1] - p0[1])
                self.lbl_pixel.config(
                    text=f"Pixel ({self.calib_axis.upper()}):  {self.pixel_distance:.2f}  px")
                self.draw_measurement()
            return
        if self.mode == "verify":
            self.points.append((x, y))
            if len(self.points) == 2:
                self.verify_real_distance()
            return

    # ---------------- Auto measure ----------------
    def auto_measure_contours(self, contours, display_frame):
        if self.scale_x is None or self.scale_y is None:
            self.lbl_contour.config(text="-- (chưa hc)")
            self.lbl_bbox.config(text="-- × --")
            self.lbl_passes.config(text=f"{len(contours)} vùng")
            return
        xs0, ys0, xs1, ys1 = 1e9, 1e9, -1e9, -1e9
        total_perim = 0.0
        for c in contours:
            x, y, w, h = cv2.boundingRect(c)
            xs0, ys0 = min(xs0, x), min(ys0, y)
            xs1, ys1 = max(xs1, x + w), max(ys1, y + h)
            total_perim += cv2.arcLength(c, True) / ((self.scale_x + self.scale_y) / 2)
        total_w_mm = (xs1 - xs0) / self.scale_x
        total_h_mm = (ys1 - ys0) / self.scale_y
        self.lbl_contour.config(text=f"{total_perim:.1f}")
        self.lbl_bbox.config(text=f"{total_w_mm:.1f} × {total_h_mm:.1f}")
        cv2.putText(display_frame, f"Vung: {len(contours)}  Tong chu vi: {total_perim:.1f} mm",
                    (30, 30), cv2.FONT_HERSHEY_SIMPLEX, 0.6, (0, 255, 255), 2)
        cv2.putText(display_frame, f"Bao: {total_w_mm:.1f} x {total_h_mm:.1f} mm",
                    (30, 55), cv2.FONT_HERSHEY_SIMPLEX, 0.6, (0, 255, 255), 2)

    # ---------------- Homography ----------------
    def start_homography_mode(self):
        if self.current_frame is None:
            messagebox.showwarning("Cảnh báo", "Hãy Start Camera trước!")
            return
        self.mode = "homography"
        self.homography_points = []
        self.homography_matrix = None
        self.homo_label.config(text="Homography:  đang lấy 4 điểm...", fg=C_WARN)

    def _order_quad(self, pts):
        p = np.array(pts, dtype=np.float32)
        s = p.sum(axis=1)
        d = p[:, 0] - p[:, 1]
        tl = p[np.argmin(s)]
        br = p[np.argmax(s)]
        tr = p[np.argmax(d)]
        bl = p[np.argmin(d)]
        return np.float32([tl, tr, br, bl])

    def finish_homography(self):
        try:
            W = float(self.homo_w_mm.get())
            H = float(self.homo_h_mm.get())
            if W <= 0 or H <= 0:
                raise ValueError
        except Exception:
            messagebox.showerror("Lỗi", "Nhập kích thước khung (mm) hợp lệ trước!")
            self.mode = "live"
            return
        src = self._order_quad(self.homography_points)
        # Y chuyển sang chiều âm (-H) để CNC chạy dao đi xuống so với Top-Left (0,0)
        dst = np.float32([[0, 0], [W, 0], [W, -H], [0, -H]])
        self.homography_matrix, _ = cv2.findHomography(src, dst)
        self.homo_label.config(
            text=f"Homography ✓  gốc=TRÊN-TRÁI  khung {W:.0f}×{H:.0f} mm", fg=C_ACCENT)
        self.lbl_calib_state.config(text=f"✓ MÁY (homography) {W:.0f}×{H:.0f}mm", fg=C_ACCENT)
        self.mode = "live"

    # ---------------- Calibration ----------------
    def capture_for_measurement(self, axis="x"):
        if self.current_frame is None:
            messagebox.showwarning("Cảnh báo", "Hãy Start Camera trước!")
            return
        self.calib_axis = axis
        self.calib_frame = self.current_frame.copy()
        self.points = []
        self.pixel_distance = 0
        self.mode = "measurement"
        huong = "NGANG (X)" if axis == "x" else "DỌC (Y)"
        self.lbl_pixel.config(text=f"Đo {huong}: click 2 điểm...")

    def draw_measurement(self):
        if self.calib_frame is None or len(self.points) != 2:
            return
        temp = self.calib_frame.copy()
        col = (0, 255, 255) if self.calib_axis == "x" else (255, 200, 0)
        cv2.line(temp, self.points[0], self.points[1], col, 3)
        for pt in self.points:
            cv2.circle(temp, pt, 9, (255, 0, 255), -1)
        target = self.sensor_canvas if self.active_tab == "sensor" else self.canvas
        self._render(target, temp)

    def calculate_ratio(self):
        try:
            real_mm = float(self.entry_mm.get())
            if real_mm <= 0:
                raise ValueError
        except Exception:
            messagebox.showerror("Lỗi", "Nhập số mm hợp lệ!")
            return
        if self.pixel_distance <= 0:
            messagebox.showwarning("Cảnh báo", "Chưa có pixel distance!")
            return
        scale = self.pixel_distance / real_mm
        if self.calib_axis == "x":
            self.scale_x = scale
        else:
            self.scale_y = scale
        self._refresh_calib_labels()
        self.mode = "live"

    def _refresh_calib_labels(self):
        sx = f"{self.scale_x:.3f}" if self.scale_x else "--"
        sy = f"{self.scale_y:.3f}" if self.scale_y else "--"
        self.lbl_ratio.config(text=f"X: {sx}   Y: {sy}  px/mm",
                              fg=C_ACCENT if (self.scale_x and self.scale_y) else C_WARN)
        if self.scale_x and self.scale_y:
            self.lbl_calib_state.config(text=f"✓ X:{sx} Y:{sy}", fg=C_ACCENT)
        elif self.scale_x or self.scale_y:
            self.lbl_calib_state.config(text=f"◐ X:{sx} Y:{sy} (thiếu 1 trục)", fg=C_WARN)
        else:
            self.lbl_calib_state.config(text="✕  CHƯA HIỆU CHUẨN", fg=C_WARN)

    # ---------------- Verify ----------------
    def start_verify_mode(self):
        has_H = self.homography_matrix is not None
        if not has_H and (self.scale_x is None or self.scale_y is None):
            messagebox.showwarning("Cảnh báo",
                                   "Cần Homography HOẶC hiệu chuẩn đủ 2 trục X, Y trước!")
            return
        self.mode = "verify"
        self.points = []
        self.lbl_verify.config(text="Real Distance:  click 2 điểm...", fg=C_WARN)

    def _px_to_machine(self, pt):
        if self.homography_matrix is not None:
            H = self.homography_matrix
            x, y = float(pt[0]), float(pt[1])
            d = H[2, 0] * x + H[2, 1] * y + H[2, 2]
            if abs(d) < 1e-12:
                d = 1e-12
            X = (H[0, 0] * x + H[0, 1] * y + H[0, 2]) / d
            Y = (H[1, 0] * x + H[1, 1] * y + H[1, 2]) / d
            return X, Y
        return pt[0] / self.scale_x, pt[1] / self.scale_y

    def verify_real_distance(self):
        if len(self.points) != 2:
            return
        has_H = self.homography_matrix is not None
        if not has_H and (self.scale_x is None or self.scale_y is None):
            return
        p1, p2 = self.points
        X1, Y1 = self._px_to_machine(p1)
        X2, Y2 = self._px_to_machine(p2)
        dx_mm, dy_mm = X2 - X1, Y2 - Y1
        real_mm = (dx_mm ** 2 + dy_mm ** 2) ** 0.5
        tag = "máy" if has_H else "rel"
        self.lbl_verify.config(
            text=f"D:{real_mm:.2f} ({tag})  X:{abs(dx_mm):.1f} Y:{abs(dy_mm):.1f}", fg=C_ACCENT)
        if self.current_frame is not None:
            temp = self.current_frame.copy()
            cv2.line(temp, p1, p2, (0, 255, 0), 3)
            cv2.circle(temp, p1, 8, (0, 255, 0), -1)
            cv2.circle(temp, p2, 8, (0, 255, 0), -1)
            cv2.putText(temp, f"{real_mm:.2f} mm", (p1[0], p1[1]-15),
                        cv2.FONT_HERSHEY_SIMPLEX, 0.8, (0, 255, 0), 2)
            target = self.sensor_canvas if self.active_tab == "sensor" else self.canvas
            self._render(target, temp)
        self.mode = "live"

    # ---------------- Export ----------------
    def _build_gcode(self):
        if not self.last_contours:
            return None

        use_H = (self.use_homography.get() and self.homography_matrix is not None)

        xs0, ys0 = 1e9, 1e9
        for c in self.last_contours:
            x, y, w, h = cv2.boundingRect(c)
            xs0, ys0 = min(xs0, x), min(ys0, y)
        origin_px = (int(xs0), int(ys0))

        if use_H:
            gen = GCodeGenerator(tool_diameter_mm=5.0, homography=self.homography_matrix)
        else:
            if self.scale_x is None or self.scale_y is None:
                return None
            gen = GCodeGenerator(self.scale_x, self.scale_y, tool_diameter_mm=5.0)

        try:
            feed_xy = float(self.feed_xy_var.get())
            feed_z = float(self.feed_z_var.get())
            z_safe = float(self.z_safe_var.get())
            z_cut = float(self.z_cut_var.get())
            spindle = int(float(self.spindle_rpm_var.get()))
            if feed_xy <= 0 or feed_z <= 0 or z_safe <= 0 or spindle <= 0:
                raise ValueError
        except Exception:
            messagebox.showerror(
                "Lỗi tham số G-code",
                "Feed XY, Feed Z, Z an toàn và Spindle phải là số dương.\n"
                "Z cạo có thể là số âm, ví dụ -0.2.")
            return None

        gen.feed_xy = feed_xy
        gen.feed_z = feed_z
        gen.z_safe = z_safe
        gen.z_cut = z_cut
        gen.spindle_rpm = spindle

        strategy = self.gcode_strategy.get()
        gcode = gen.generate(self.last_contours, origin_px, strategy=strategy,
                             cut_axis=self.cut_axis.get(), 
                             swap_xy=self.swap_xy_var.get(),
                             invert_x=self.invert_x_var.get(),
                             invert_y=self.invert_y_var.get())
        self.last_generator = gen
        fname = f"solar_{strategy}_{datetime.now():%H%M%S}.nc"
        path = os.path.join(os.getcwd(), fname)
        with open(path, "w", encoding="utf-8") as f:
            f.write(gcode)
        self.gcode_text.delete("1.0", tk.END)
        self.gcode_text.insert(tk.END, gcode)
        self.view3d.set_paths(gen.paths, gen.z_cut, gen.z_safe)
        self.lbl_passes.config(text=f"{len(gen.paths)} ({gen.n_regions} vùng)")
        self.lbl_gcode.config(text=f"✓ {fname}", fg=C_ACCENT)
        return gcode, path, gen

    def export_gcode(self):
        if not self.last_contours:
            messagebox.showwarning("Cảnh báo", "Chưa detect được vùng nào!")
            return
        use_H = (self.use_homography.get() and self.homography_matrix is not None)
        if not use_H and (self.scale_x is None or self.scale_y is None):
            messagebox.showwarning(
                "Cảnh báo",
                "Chưa có hệ toạ độ!\n\n"
                "Chọn 1 trong 2:\n"
                "• Set Homography 4 điểm (toạ độ máy).\n"
                "• Hoặc hiệu chuẩn đủ 2 trục X, Y (toạ độ tương đối góc phôi).")
            return
        res = self._build_gcode()
        if res:
            _, path, gen = res
            mode = "Homography" if use_H else "Scale 2 trục"
            print(f">>> G-code [{mode}] saved: {path} ({len(gen.paths)} passes, {gen.n_regions} regions)")

    # ---------------- Mach3 ----------------
    def connect_mach3(self):
        if not HAVE_MACH3 or self.mach is None:
            messagebox.showerror(
                "Lỗi",
                "Không nạp được mach3_controller.py.\n"
                f"Chi tiết: {_MACH3_IMPORT_ERR or 'thiếu file cùng thư mục'}\n\n"
                "Đảm bảo mach3_controller.py nằm CÙNG thư mục với file này.")
            return
        if not _CTRL_HAVE_WIN32:
            messagebox.showerror(
                "Lỗi pywin32",
                "pywin32 chưa khả dụng trong Python đang chạy.")
            return
        if self.mach.connect():
            self.lbl_mach.config(text="Mach3:  đã kết nối ✓", fg=C_ACCENT)
        else:
            self.lbl_mach.config(text="Mach3:  lỗi kết nối", fg=C_DANGER)

    def emergency_hold(self):
        self.auto_running = False
        if self.mach and self.mach.connected:
            self.mach.feed_hold()
        self.btn_auto.config(text="▶▶  BẮT ĐẦU TỰ ĐỘNG")
        self.lbl_auto.config(text=f"Chu trình: {self.cycle_count}  ·  ĐÃ DỪNG", fg=C_DANGER)

    def toggle_auto(self):
        if self.auto_running:
            self.auto_running = False
            self.btn_auto.config(text="▶▶  BẮT ĐẦU TỰ ĐỘNG")
            self.lbl_auto.config(text=f"Chu trình: {self.cycle_count}  ·  tạm dừng", fg=C_WARN)
            return
        if not self.running:
            messagebox.showwarning("Cảnh báo", "Hãy Start Camera trước!")
            return
        has_H = (self.use_homography.get() and self.homography_matrix is not None)
        if not has_H and (self.scale_x is None or self.scale_y is None):
            messagebox.showwarning("Cảnh báo",
                                   "Chưa có hệ toạ độ (Homography hoặc scale 2 trục)!")
            return
        if not (self.mach and self.mach.connected):
            messagebox.showwarning("Cảnh báo", "Chưa kết nối Mach3!")
            return
        self.auto_running = True
        self.btn_auto.config(text="⏹  DỪNG TỰ ĐỘNG")
        self.lbl_auto.config(text=f"Chu trình: {self.cycle_count}  ·  đang chạy...", fg=C_ACCENT)
        self._auto_state = "scan"
        self._auto_step()

    def _auto_step(self):
        if not self.auto_running:
            return

        state = getattr(self, "_auto_state", "scan")

        if state == "scan":
            if not self.last_contours:
                self.lbl_auto.config(text="Chờ detect vùng...", fg=C_WARN)
                self.root.after(300, self._auto_step)
                return
            res = self._build_gcode()
            if not res:
                self.lbl_auto.config(text="Lỗi sinh G-code, thử lại...", fg=C_DANGER)
                self.root.after(500, self._auto_step)
                return
            self._auto_gpath = res[1]
            self._auto_state = "load"
            self.root.after(50, self._auto_step)

        elif state == "load":
            self.mach.load_file(self._auto_gpath)
            self._auto_state = "start"
            self.root.after(500, self._auto_step)

        elif state == "start":
            self.mach.cycle_start()
            self.lbl_auto.config(
                text=f"Chu trình: {self.cycle_count}  ·  đang gia công...", fg=C_ACCENT2)
            self._auto_state = "wait_run_begin"
            self._wait_ticks = 0
            self.root.after(400, self._auto_step)

        elif state == "wait_run_begin":
            self._wait_ticks += 1
            if self.mach.is_running():
                self._auto_state = "wait_run_end"
                self.root.after(300, self._auto_step)
            elif self._wait_ticks > 25:
                self._auto_state = "wait_run_end"
                self.root.after(300, self._auto_step)
            else:
                self.root.after(400, self._auto_step)

        elif state == "wait_run_end":
            if self.mach.is_running():
                px, py, pz = self.mach.get_position()
                self.lbl_auto.config(
                    text=f"Gia công...  X{px:.1f} Y{py:.1f} Z{pz:.1f}", fg=C_ACCENT2)
                self.root.after(400, self._auto_step)
            else:
                self.cycle_count += 1
                self._auto_state = "settle"
                self.lbl_auto.config(
                    text=f"Chu trình {self.cycle_count} xong · dao đã về gốc", fg=C_ACCENT)
                self.root.after(int(self.settle_sec.get() * 1000), self._auto_step)

        elif state == "settle":
            if self.auto_running:
                self._auto_state = "scan"
                self.lbl_auto.config(
                    text=f"Chu trình: {self.cycle_count}  ·  quét lại...", fg=C_ACCENT)
                self.root.after(200, self._auto_step)

    # ---------------- Reset ----------------
    def reset_all(self):
        self.stop_recording()
        self.auto_running = False
        if hasattr(self, "btn_auto"):
            self.btn_auto.config(text="▶▶  BẮT ĐẦU TỰ ĐỘNG")
        self.mode = "live"
        self.points = []
        self.homography_points = []
        self.homography_matrix = None
        self.pixel_distance = 0
        self.scale_x = None
        self.scale_y = None
        self.calib_axis = "x"
        self.last_contours = []
        self.last_generator = None
        self.lbl_pixel.config(text="Pixel Distance:  --  px")
        self.lbl_ratio.config(text="X: --   Y: --  px/mm", fg=C_WARN)
        self.lbl_calib_state.config(text="✕  CHƯA HIỆU CHUẨN", fg=C_WARN)
        self.lbl_verify.config(text="Real Distance:  --  mm", fg=C_ACCENT)
        self.lbl_contour.config(text="--")
        self.lbl_bbox.config(text="-- × --")
        self.lbl_passes.config(text="--")
        self.lbl_gcode.config(text="Chưa xuất G-code", fg=C_MUTED)
        self.homo_label.config(text="Homography:  chưa setup", fg=C_MUTED)
        self.lbl_auto.config(text="Chu trình: 0  ·  trạng thái: nghỉ", fg=C_SUB)
        self.cycle_count = 0
        self.gcode_text.delete("1.0", tk.END)
        self.view3d.set_paths([], -0.2, 5.0)

    def on_close(self):
        self.stop_recording()
        self.stop_camera()
        self.root.destroy()


# ============================================================
def _enable_dpi_awareness():
    try:
        ctypes.windll.shcore.SetProcessDpiAwareness(1)
    except Exception:
        try:
            ctypes.windll.user32.SetProcessDPIAware()
        except Exception:
            pass


if __name__ == "__main__":
    _enable_dpi_awareness()
    root = tk.Tk()
    app = SolarStationApp(root)
    root.protocol("WM_DELETE_WINDOW", app.on_close)
    try:
        root.state("zoomed")
    except Exception:
        try:
            root.attributes("-zoomed", True)
        except Exception:
            pass
    root.mainloop()
