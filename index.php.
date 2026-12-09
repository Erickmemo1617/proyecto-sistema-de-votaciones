<?php
// Sistema de encuestas y votaciones. Requiere PHP 7.4+ con pdo_sqlite.
session_start();

$dir = __DIR__ . '/data';
if (!is_dir($dir)) {
    mkdir($dir, 0755);
    file_put_contents("$dir/.htaccess", "Require all denied\n");
}
$db = new PDO("sqlite:$dir/encuestas.sqlite");
$db->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
$db->exec("PRAGMA foreign_keys = ON");
$db->exec("CREATE TABLE IF NOT EXISTS encuestas(id INTEGER PRIMARY KEY, pregunta TEXT NOT NULL);
CREATE TABLE IF NOT EXISTS opciones(id INTEGER PRIMARY KEY, encuesta_id INTEGER NOT NULL REFERENCES encuestas(id), texto TEXT NOT NULL);
CREATE TABLE IF NOT EXISTS votos(encuesta_id INTEGER NOT NULL, opcion_id INTEGER NOT NULL REFERENCES opciones(id), votante TEXT NOT NULL, UNIQUE(encuesta_id, votante));");

function crear(PDO $db, string $pregunta, array $opciones): int {
    $db->beginTransaction();
    $db->prepare("INSERT INTO encuestas(pregunta) VALUES(?)")->execute([$pregunta]);
    $id = (int)$db->lastInsertId();
    $st = $db->prepare("INSERT INTO opciones(encuesta_id, texto) VALUES(?,?)");
    foreach ($opciones as $o) $st->execute([$id, $o]);
    $db->commit();
    return $id;
}
if (!$db->query("SELECT COUNT(*) FROM encuestas")->fetchColumn()) {
    crear($db, '¿Cuál es tu lenguaje de programación favorito?', ['PHP', 'JavaScript', 'Python', 'Java']);
}

function e($t): string { return htmlspecialchars((string)$t, ENT_QUOTES, 'UTF-8'); }
function ir(string $url) { header("Location: $url"); exit; }

$votante = $_COOKIE['votante'] ?? '';
if (!is_string($votante) || !preg_match('/^[a-f0-9]{32}$/', $votante)) {
    $votante = bin2hex(random_bytes(16));
    setcookie('votante', $votante, ['expires' => time() + 31536000, 'httponly' => true, 'samesite' => 'Lax']);
}
$_SESSION['csrf'] = $_SESSION['csrf'] ?? bin2hex(random_bytes(16));

if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    if (!hash_equals($_SESSION['csrf'], (string)($_POST['csrf'] ?? ''))) ir('index.php');
    if (($_POST['accion'] ?? '') === 'crear') {
        $pregunta = trim((string)($_POST['pregunta'] ?? ''));
        $ops = array_values(array_unique(array_filter(array_map('trim', (array)($_POST['opciones'] ?? [])), 'strlen')));
        if ($pregunta === '' || count($ops) < 2) {
            $_SESSION['aviso'] = 'Escribe una pregunta y al menos 2 opciones distintas.';
            ir('index.php?v=nueva');
        }
        ir('index.php?id=' . crear($db, $pregunta, array_slice($ops, 0, 8)));
    }
    $id = (int)($_POST['id'] ?? 0);
    $op = (int)($_POST['opcion'] ?? 0);
    $st = $db->prepare("SELECT 1 FROM opciones WHERE id=? AND encuesta_id=?");
    $st->execute([$op, $id]);
    if ($st->fetchColumn()) {
        $st = $db->prepare("INSERT OR IGNORE INTO votos VALUES(?,?,?)");
        $st->execute([$id, $op, $votante]);
        if ($st->rowCount()) $_SESSION['sello'] = true;
    }
    ir("index.php?id=$id");
}

$aviso = $_SESSION['aviso'] ?? '';
$sello = $_SESSION['sello'] ?? false;
unset($_SESSION['aviso'], $_SESSION['sello']);

$encuesta = null;
if (isset($_GET['id'])) {
    $st = $db->prepare("SELECT * FROM encuestas WHERE id=?");
    $st->execute([(int)$_GET['id']]);
    $encuesta = $st->fetch(PDO::FETCH_ASSOC);
}
?>
<!doctype html>
<html lang="es">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Urna: encuestas y votaciones</title>
<link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:wght@400;600;800&display=swap" rel="stylesheet">
<style>
:root{--fondo:#4531d8;--papel:#fff;--tinta:#17123f;--sol:#ffd23f;--rosa:#ff5d8f;--suave:#eeecff}
*{box-sizing:border-box;margin:0}
body{font-family:'Bricolage Grotesque',system-ui,sans-serif;background:var(--fondo);color:var(--tinta);min-height:100vh;padding:20px}
main{max-width:640px;margin:auto}
nav{display:flex;justify-content:space-between;align-items:center;gap:12px;color:#fff;margin-bottom:32px}
nav a{color:inherit;text-decoration:none}
.logo{font-size:1.8rem;font-weight:800}
h1{color:#fff;font-size:clamp(2rem,7vw,3.2rem);line-height:1.05;margin-bottom:24px}
.papel{display:block;background:var(--papel);border-radius:18px;padding:22px;margin-bottom:16px;box-shadow:6px 8px 0 var(--tinta);position:relative;animation:entrar .5s both}
a.papel{color:inherit;text-decoration:none;transition:translate .2s,rotate .2s}
a.papel:hover{translate:0 -4px;rotate:-.6deg}
h2{font-size:1.35rem;margin-bottom:6px;overflow-wrap:anywhere}
.boton{display:inline-block;border:0;border-radius:99px;background:var(--sol);color:var(--tinta)!important;font:800 1rem inherit;font-family:inherit;padding:12px 22px;cursor:pointer;transition:scale .15s}
.boton:hover{scale:1.05}.boton:active{scale:.95}
.opcion{display:flex;gap:12px;align-items:center;border:2px solid var(--suave);border-radius:12px;padding:14px;margin:10px 0;cursor:pointer;transition:.2s;overflow-wrap:anywhere}
.opcion:has(:checked){border-color:var(--fondo);background:var(--suave);translate:6px 0}
input[type=radio]{accent-color:var(--fondo);width:20px;height:20px;flex:none}
input[type=text]{width:100%;font:inherit;padding:13px;border:2px solid var(--suave);border-radius:12px;margin:6px 0}
:focus-visible{outline:3px solid var(--rosa);outline-offset:2px}
.fila{display:flex;justify-content:space-between;gap:12px;margin-top:18px;overflow-wrap:anywhere}
.barra{height:16px;background:var(--suave);border-radius:99px;overflow:hidden;margin-top:6px}
.barra i{display:block;height:100%;background:var(--fondo);border-radius:99px;animation:crecer 1.1s cubic-bezier(.2,.8,.2,1) both}
.lider .barra i{background:var(--rosa)}
.sello{position:absolute;right:10px;top:-24px;border:4px double var(--rosa);color:var(--rosa);background:#fff;border-radius:10px;padding:8px 14px;font-weight:800;rotate:8deg;animation:sellar .6s .3s both}
.aviso{background:var(--sol);padding:14px;border-radius:12px;margin-bottom:16px}
@keyframes entrar{from{opacity:0;transform:translateY(24px)}}
@keyframes crecer{from{width:0}}
@keyframes sellar{from{opacity:0;scale:2.5;rotate:-20deg}}
@media(prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}}
</style>
</head>
<body>
<main>
<nav><a class="logo" href="index.php">🗳️ Urna</a><a class="boton" href="index.php?v=nueva">Crear encuesta</a></nav>

<?php if (($_GET['v'] ?? '') === 'nueva'): ?>
    <h1>Haz tu pregunta</h1>
    <?php if ($aviso): ?><p class="aviso"><?= e($aviso) ?></p><?php endif ?>
    <form method="post" class="papel">
        <input type="hidden" name="csrf" value="<?= e($_SESSION['csrf']) ?>">
        <input type="hidden" name="accion" value="crear">
        <input type="text" name="pregunta" placeholder="Pregunta" maxlength="150" required>
        <div id="opciones">
            <input type="text" name="opciones[]" placeholder="Opción 1" maxlength="80" required>
            <input type="text" name="opciones[]" placeholder="Opción 2" maxlength="80" required>
        </div>
        <p class="fila"><button type="button" class="boton" id="mas">Añadir opción</button><button class="boton">Publicar encuesta</button></p>
    </form>

<?php elseif ($encuesta):
    $st = $db->prepare("SELECT o.id, o.texto, COUNT(v.votante) n FROM opciones o LEFT JOIN votos v ON v.opcion_id=o.id WHERE o.encuesta_id=? GROUP BY o.id ORDER BY o.id");
    $st->execute([$encuesta['id']]);
    $ops = $st->fetchAll(PDO::FETCH_ASSOC);
    $total = array_sum(array_column($ops, 'n'));
    $max = max(array_column($ops, 'n'));
    $st = $db->prepare("SELECT 1 FROM votos WHERE encuesta_id=? AND votante=?");
    $st->execute([$encuesta['id'], $votante]);
    $yaVoto = (bool)$st->fetchColumn();
?>
    <h1><?= e($encuesta['pregunta']) ?></h1>
    <?php if ($yaVoto): ?>
        <section class="papel">
            <?php if ($sello): ?><span class="sello">¡Voto registrado!</span><?php endif ?>
            <h2>Resultados</h2>
            <p><?= (int)$total ?> <?= $total == 1 ? 'voto' : 'votos' ?></p>
            <?php foreach ($ops as $o): $p = $total ? round($o['n'] * 100 / $total) : 0; ?>
                <div class="<?= $o['n'] == $max ? 'lider' : '' ?>">
                    <p class="fila"><span><?= e($o['texto']) ?></span><b><?= $p ?>%</b></p>
                    <div class="barra"><i style="width:<?= $p ?>%"></i></div>
                </div>
            <?php endforeach ?>
        </section>
    <?php else: ?>
        <form method="post" class="papel">
            <input type="hidden" name="csrf" value="<?= e($_SESSION['csrf']) ?>">
            <input type="hidden" name="id" value="<?= (int)$encuesta['id'] ?>">
            <?php foreach ($ops as $o): ?>
                <label class="opcion"><input type="radio" name="opcion" value="<?= (int)$o['id'] ?>" required><?= e($o['texto']) ?></label>
            <?php endforeach ?>
            <button class="boton">Votar</button>
        </form>
    <?php endif ?>

<?php else: ?>
    <h1>Tu opinión cuenta. Elige una encuesta y vota.</h1>
    <?php foreach ($db->query("SELECT e.*, COUNT(v.votante) n FROM encuestas e LEFT JOIN votos v ON v.encuesta_id=e.id GROUP BY e.id ORDER BY e.id DESC") as $i => $f): ?>
        <a class="papel" style="animation-delay:<?= min($i, 8) * 90 ?>ms" href="index.php?id=<?= (int)$f['id'] ?>">
            <h2><?= e($f['pregunta']) ?></h2>
            <p><?= (int)$f['n'] ?> <?= $f['n'] == 1 ? 'voto' : 'votos' ?></p>
        </a>
    <?php endforeach ?>
<?php endif ?>
</main>
<script>
const mas = document.getElementById('mas');
if (mas) mas.onclick = () => {
  const caja = document.getElementById('opciones');
  const n = caja.children.length + 1;
  if (n > 8) return;
  const campo = caja.firstElementChild.cloneNode();
  campo.value = '';
  campo.required = false;
  campo.placeholder = 'Opción ' + n;
  caja.appendChild(campo);
  campo.focus();
  if (n === 8) mas.hidden = true;
};
</script>
</body>
</html>
