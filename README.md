# MCP IO

Universal I/O backbone for device integration into the MCP ecosystem.
`mcp_io` ships the protocol-independent core — the **4-Primitive
Contract** (`describe` / `read` / `execute` / `subscribe`), policy
engine with interlock evaluation, plan/commit two-phase execution,
job manager with cooperative cancel, telemetry hook, and shared
type system from `mcp_bundle`.

Concrete protocol implementations live in companion packages:

| Package | Protocol | Production transport |
|---|---|---|
| `mcp_io_websocket` | RFC 6455 (text + binary) | dart:io WebSocket |
| `mcp_io_http` | HTTP REST + SSE | dart:io HttpClient |
| `mcp_io_mqtt` | MQTT v3.1.1 / v5 | dart:io Socket / TLS / WS |
| `mcp_io_serial` | UART / RS-232 / RS-485 / USB-CDC | libserialport FFI |
| `mcp_io_can` | CAN 2.0A/B + CAN-FD | Linux SocketCAN FFI |
| `mcp_io_modbus` | Modbus TCP / RTU / ASCII | dart:io Socket + RTU-over-TCP |
| `mcp_io_opcua` | OPC UA Binary | dart:io Socket |
| `mcp_io_scpi` | SCPI / IEEE 488.2 | dart:io Socket |

## What this core ships

- **AdapterBase** — base class adapters extend; provides 4-Primitive
  surface (describe / read / execute / subscribe), connection state,
  emergency stop hook.
- **Models** — `DeviceDescriptor`, `ReadSpec` / `ReadResult` /
  `PayloadEnvelope`, `Command` / `CommandResult`, `TopicSpec`, all
  re-exported from `mcp_bundle`.
- **PolicyEngine** — rule matching (priority order, ties keep the order of
  the store; action / target prefix / actor role / safety class / transport)
  → bounds check → rate limit (per rule, action and target) → interlock → approval.
  Default decision applies when no rule matches.
- **Plan / Commit** — `planEvaluate(...)` returns a plan; the command is
  only sent on `commitExecute(planId, actorId)`. A plan the policy denied
  cannot be committed, and a committed plan leaves an audit record.
- **JobManager** — cooperative-cancel long-running operations
  surfaced as `io.list_jobs` / `io.get_job` / `io.cancel_job`.
- **IoMetrics** — pluggable telemetry sink (`NoopIoMetrics` /
  `InMemoryIoMetrics` shipped; production sinks integrate with
  whichever observability stack the host project uses).
- **MCP-tool dispatcher** — exposes the 4-Primitive surface as
  MCP tools so an LLM (or any MCP client) can talk to any
  registered adapter without protocol-specific glue.

## Quick start

```dart
import 'package:mcp_bundle/mcp_bundle.dart';
import 'package:mcp_bundle/ports.dart' show StubIoPolicyPort;
import 'package:mcp_io/mcp_io.dart';

Future<void> wire(AdapterManifest manifest, IoDevicePort adapter) async {
  // 1) The runtime owns registry, policy, audit, streaming, queue, jobs.
  final runtime = IoRuntime(
    policyPort: StubIoPolicyPort(),
    auditPort: InMemoryAuditPort(),
  );
  await runtime.initialize();

  // 2) Register an adapter (one of the protocol packages above) and
  //    discover its devices.
  await runtime.registry.registerAdapter(manifest, adapter);
  await runtime.registry.discover();

  // 3) Drive it through the 4-Primitive surface. Reads are not policy
  //    gated; execute goes through policy, audit and the command queue.
  final result = await runtime.read(
    const ReadSpec(targets: ['sensor-1/temperature']),
  );
  for (final item in result.items) {
    final value = item.envelope?.payload.value;
  }

  final done = await runtime.execute(
    const Command(action: 'set', target: 'io://sensor-1/valve'),
    actor: const ActorContext(actorId: 'operator-1', role: 'operator'),
  );

  // 4) Subscribe for streaming reads.
  final subscription = await runtime.subscribe(
    const TopicSpec(uri: 'io://sensor-1/temperature', mode: TopicMode.poll),
    consumerId: 'dashboard',
  );
  subscription.stream.listen((env) {
    final value = env.payload.value;
  });
}
```

### Policy rules

`PolicyRule` and `PolicyCondition` for device I/O come from
`package:mcp_bundle/ports.dart`. The main `mcp_bundle` library exports a
different `PolicyRule`; a file that imports both writes
`import 'package:mcp_bundle/mcp_bundle.dart' hide PolicyRule, PolicyCondition;`.

```dart
import 'package:mcp_bundle/ports.dart' show PolicyRule, PolicyCondition;
import 'package:mcp_io/mcp_io.dart';

final policyPort = InMemoryIoPolicyPort(initialRules: const [
  PolicyRule(
    id: 'allow-operators',
    name: 'Operators may set valves',
    when: PolicyCondition(action: 'set', actorRoleIn: ['operator']),
    allow: true,
    priority: 10,
  ),
]);

final runtime = IoRuntime(
  policyPort: policyPort,
  auditPort: InMemoryAuditPort(),
);
```

The `io.*` MCP tools (`IoTools`) take `actorId` and `role` from their
arguments: the host decides who may call them and must not pass a role the
caller claims for itself.

## Learn more

- **Samples** — runnable examples: [github.com/makemind-academy](https://github.com/makemind-academy)
- **Lessons** — step-by-step courses: [academy.makemind.dev](https://academy.makemind.dev)
- **Magazine** — articles and case studies: [makemind.dev](https://makemind.dev)

## Support

- Issues: https://github.com/app-appplayer/mcp_io/issues
- Discussions: https://github.com/app-appplayer/mcp_io/discussions

## License

MIT — see [LICENSE](LICENSE).
