<?php

/**
 * ============================================
 * ChronoFlux Nexus Engine (CFN)
 * A time-aware micro framework + event core
 * ============================================
 */

/* ---------------------------
 * Utility: Logger
 * --------------------------- */
class CFNLogger {
    public static function info($msg) {
        echo "[INFO] " . date("H:i:s") . " - $msg\n";
    }

    public static function error($msg) {
        echo "[ERROR] " . date("H:i:s") . " - $msg\n";
    }

    public static function debug($msg) {
        echo "[DEBUG] " . date("H:i:s") . " - $msg\n";
    }
}

/* ---------------------------
 * Dependency Injection Container
 * --------------------------- */
class CFNContainer {
    private array $bindings = [];
    private array $singletons = [];

    public function bind(string $key, callable $resolver) {
        $this->bindings[$key] = $resolver;
    }

    public function singleton(string $key, callable $resolver) {
        $this->singletons[$key] = $resolver;
    }

    public function make(string $key) {
        if (isset($this->singletons[$key])) {
            static $instances = [];
            if (!isset($instances[$key])) {
                $instances[$key] = ($this->singletons[$key])($this);
            }
            return $instances[$key];
        }

        if (isset($this->bindings[$key])) {
            return ($this->bindings[$key])($this);
        }

        throw new Exception("CFNContainer: Service not found -> $key");
    }
}

/* ---------------------------
 * Request / Response Layer
 * --------------------------- */
class CFNRequest {
    public function __construct(
        public string $method,
        public string $path,
        public array $query = [],
        public array $body = []
    ) {}
}

class CFNResponse {
    public function __construct(
        public int $status = 200,
        public array $headers = [],
        public string $content = ""
    ) {}

    public function send() {
        http_response_code($this->status);
        foreach ($this->headers as $k => $v) {
            header("$k: $v");
        }
        echo $this->content;
    }
}

/* ---------------------------
 * Event Bus (core of chaos)
 * --------------------------- */
class CFNEventBus {
    private array $listeners = [];

    public function on(string $event, callable $handler) {
        $this->listeners[$event][] = $handler;
    }

    public function emit(string $event, mixed $payload = null) {
        CFNLogger::debug("Event fired: $event");

        foreach ($this->listeners[$event] ?? [] as $handler) {
            $handler($payload);
        }
    }
}

/* ---------------------------
 * Router (mini but powerful)
 * --------------------------- */
class CFNRouter {
    private array $routes = [];

    public function add(string $method, string $path, callable $handler) {
        $this->routes[] = compact('method', 'path', 'handler');
    }

    public function dispatch(CFNRequest $req): CFNResponse {
        foreach ($this->routes as $route) {
            if ($route['method'] === $req->method && $route['path'] === $req->path) {
                return $route['handler']($req);
            }
        }

        return new CFNResponse(404, [], "ChronoFlux: Route not found");
    }
}

/* ---------------------------
 * Middleware Pipeline
 * --------------------------- */
class CFNMiddlewarePipeline {
    private array $middlewares = [];

    public function add(callable $middleware) {
        $this->middlewares[] = $middleware;
    }

    public function handle(CFNRequest $req, callable $core) {
        $stack = array_reduce(
            array_reverse($this->middlewares),
            fn($next, $mw) => fn($req) => $mw($req, $next),
            $core
        );

        return $stack($req);
    }
}

/* ---------------------------
 * In-memory "Quantum DB"
 * --------------------------- */
class CFNQuantumDB {
    private array $data = [];

    public function insert(string $table, array $row) {
        $this->data[$table][] = $row;
    }

    public function all(string $table): array {
        return $this->data[$table] ?? [];
    }

    public function find(string $table, callable $fn): array {
        return array_values(array_filter($this->data[$table] ?? [], $fn));
    }
}

/* ---------------------------
 * Scheduler (time distortion layer)
 * --------------------------- */
class CFNScheduler {
    private array $jobs = [];

    public function everySeconds(int $seconds, callable $job) {
        $this->jobs[] = [$seconds, $job, microtime(true)];
    }

    public function tick() {
        $now = microtime(true);

        foreach ($this->jobs as &$job) {
            [$interval, $task, $last] = $job;

            if (($now - $last) >= $interval) {
                CFNLogger::info("Running scheduled job...");
                $task();
                $job[2] = $now;
            }
        }
    }
}

/* ---------------------------
 * Core Application Kernel
 * --------------------------- */
class ChronoFluxKernel {
    public CFNContainer $container;
    public CFNRouter $router;
    public CFNEventBus $events;
    public CFNMiddlewarePipeline $pipeline;
    public CFNQuantumDB $db;
    public CFNScheduler $scheduler;

    public function __construct() {
        $this->container = new CFNContainer();
        $this->router = new CFNRouter();
        $this->events = new CFNEventBus();
        $this->pipeline = new CFNMiddlewarePipeline();
        $this->db = new CFNQuantumDB();
        $this->scheduler = new CFNScheduler();

        $this->boot();
    }

    private function boot() {
        CFNLogger::info("Booting ChronoFlux Nexus Engine...");

        $this->events->emit("kernel.boot");
    }

    public function handle(CFNRequest $req): CFNResponse {
        return $this->pipeline->handle($req, fn($req) => $this->router->dispatch($req));
    }

    public function runSchedulerLoop(int $iterations = 3) {
        for ($i = 0; $i < $iterations; $i++) {
            $this->scheduler->tick();
            usleep(500000);
        }
    }
}

/* ---------------------------
 * Example usage of CFN
 * --------------------------- */

$app = new ChronoFluxKernel();

/* Middleware */
$app->pipeline->add(function ($req, $next) {
    CFNLogger::info("Middleware: Request intercepted " . $req->path);
    return $next($req);
});

/* Event Listener */
$app->events->on("kernel.boot", function () use ($app) {
    CFNLogger::info("Event: Kernel fully booted.");

    $app->db->insert("logs", [
        "event" => "boot",
        "time" => time()
    ]);
});

/* Routes */
$app->router->add("GET", "/time", function ($req) {
    return new CFNResponse(200, [], "Server time: " . date("c"));
});

$app->router->add("GET", "/db", function ($req) use ($app) {
    return new CFNResponse(200, [], json_encode($app->db->all("logs")));
});

/* Scheduler job */
$app->scheduler->everySeconds(1, function () {
    CFNLogger::info("ChronoFlux heartbeat pulse...");
});

/* Simulated request */
$response = $app->handle(new CFNRequest("GET", "/time"));
$response->send();

/* Run time system */
$app->runSchedulerLoop(5);

?>