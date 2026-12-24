---
layout: blog
title: 'Kubernetes v1.38：DRA 新进展'
draft: true
slug: kubernetes-v1-38-dra-updates
author: >
  [Swati Gupta](https://github.com/guptaNswati)
translator: >
  [Paco Xu](https://github.com/pacoxu) (DaoCloud)
---
<!--
layout: blog
title: 'Kubernetes v1.38: DRA Updates'
draft: true
slug: kubernetes-v1-38-dra-updates
author: >
  [Swati Gupta](https://github.com/guptaNswati)
-->

<!--
Kubernetes v1.38 brings three Dynamic Resource Allocation (DRA) features
to Stable. Drivers can describe how partitions of a device share its
underlying hardware, how much of a device's capacity each allocation
consumes, and when an allocated device is ready for a Pod.
-->
Kubernetes v1.38 让三项动态资源分配（Dynamic Resource Allocation，DRA）特性进阶至 Stable。
驱动可以描述设备的各个分区如何共享其底层硬件、
每次分配会消耗多少设备容量，
以及已分配的设备何时可供 Pod 使用。

<!--
This release also builds on the
[extended resource support that became Stable in v1.37](/blog/2026/09/03/kubernetes-v1-37-dra-updates/).
A Pod can already request a resource such as `example.com/gpu` while DRA
handles the allocation. In v1.38, a new Alpha feature lets cluster operators
define how much device capacity each unit of that extended resource requests.
-->
此版本还在
[v1.37 中进阶至 Stable 的扩展资源支持](/zh-cn/blog/2026/09/03/kubernetes-v1-37-dra-updates/)的基础上更进一步。
Pod 已经可以请求 `example.com/gpu` 这类资源，并由 DRA 负责分配。
在 v1.38 中，一项新的 Alpha 特性允许集群运维人员定义：
每一个单位的此类扩展资源要请求多少设备容量。

<!--
## What's Stable in v1.38
-->
## v1.38 中的稳定特性 { #whats-stable-in-v1-38 }

<!--
### Partitionable devices
-->
### 可分区设备 { #partitionable-devices }

<!--
[Partitionable devices](/docs/concepts/resource-management/dynamic-resource-allocation/capacity-sharing/#partitionable-devices) let
a driver advertise overlapping device configurations in ResourceSlices. For
example, a driver can advertise a whole accelerator and several smaller
partitions backed by the same hardware. Each device declares how much of a
set of shared counters it consumes, and the scheduler uses those counters to
prevent conflicting allocations. While the whole accelerator is allocated,
the scheduler does not allocate any of its partitions. When the whole
accelerator is free, the scheduler can allocate any combination of
partitions whose combined counter consumption fits. The
`DRAPartitionableDevices` feature gate is locked on. For the design, see
[KEP-4815](https://www.kubernetes.dev/resources/keps/4815/).
-->
[可分区设备](/zh-cn/docs/concepts/resource-management/dynamic-resource-allocation/capacity-sharing/#partitionable-devices)允许驱动在
ResourceSlice 中发布相互重叠的设备配置。
例如，驱动可以同时发布一整块加速器以及由同一硬件支撑的若干较小分区。
每个设备都会声明自己消耗一组共享计数器中的多少额度，
调度器则利用这些计数器来防止相互冲突的分配。
当整块加速器已被分配时，调度器不会再分配它的任何分区。
当整块加速器空闲时，调度器可以分配任意分区组合，
只要这些分区合计消耗的计数器额度不超出上限。
`DRAPartitionableDevices` 特性门控已锁定为启用。
设计细节请参阅 [KEP-4815](https://www.kubernetes.dev/resources/keps/4815/)。

<!--
### Device binding conditions
-->
### 设备绑定条件 { #device-binding-conditions }

<!--
With [device binding conditions](/docs/concepts/resource-management/dynamic-resource-allocation/how-dra-works/#device-binding-conditions),
a driver can declare conditions that must be met before the scheduler binds
a Pod to a node. During the `PreBind` phase, the scheduler waits until those
conditions are true in the ResourceClaim status. For example, a controller
that attaches a fabric-connected device to a node can set a condition once
the attachment is complete. If a binding failure condition becomes true, or
the conditions are not met within the scheduler's `bindingTimeout`
(10 minutes by default), the scheduler clears the allocation and tries to
schedule the Pod again. The `DRADeviceBindingConditions` feature gate is
locked on. For the design, see
[KEP-5007](https://www.kubernetes.dev/resources/keps/5007/).
-->
借助[设备绑定条件](/zh-cn/docs/concepts/resource-management/dynamic-resource-allocation/how-dra-works/#device-binding-conditions)，
驱动可以声明在调度器将 Pod 绑定到节点之前必须满足的条件。
在 `PreBind` 阶段，调度器会一直等待，直到这些条件在 ResourceClaim 状态中变为 true。
例如，负责将通过交换架构（Fabric）连接的设备挂接到节点的控制器，可以在挂接完成后设置一个条件。
如果某个绑定失败条件变为 true，
或者这些条件未能在调度器的 `bindingTimeout`（默认 10 分钟）内得到满足，
调度器会清除此次分配并尝试重新调度该 Pod。
`DRADeviceBindingConditions` 特性门控已锁定为启用。
设计细节请参阅 [KEP-5007](https://www.kubernetes.dev/resources/keps/5007/)。

<!--
### Consumable capacity and fractional capacity ranges
-->
### 可消耗容量与小数容量范围 { #consumable-capacity-and-fractional-capacity-ranges }

<!--
[Consumable capacity](/docs/concepts/resource-management/dynamic-resource-allocation/capacity-sharing/#consumable-capacity) lets
multiple independent allocations draw from one device's capacity. A driver
can set `allowMultipleAllocations: true` on an accelerator with 48 GiB of
memory and add a request policy that governs how requests consume that
memory. If one claim consumes 16 GiB and another consumes 24 GiB, the
scheduler accounts for both and has 8 GiB left to allocate.
-->
[可消耗容量](/zh-cn/docs/concepts/resource-management/dynamic-resource-allocation/capacity-sharing/#consumable-capacity)允许多个相互独立的分配从同一设备的容量中取用。
驱动可以在一块具有 48 GiB 内存的加速器上设置 `allowMultipleAllocations: true`，
并添加请求策略来约束各个请求如何消耗这些内存。
如果一个申领消耗 16 GiB，另一个申领消耗 24 GiB，
调度器会把两者都计入，此时还剩 8 GiB 可供分配。

<!--
[Fractional capacity ranges](/docs/concepts/resource-management/dynamic-resource-allocation/capacity-sharing/#fractional-capacity-range)
also graduate to Stable. They let the minimum,
maximum, and step of a capacity request policy's valid range use fractional
quantities with up to three decimal places, such as half-unit increments.
Although these are Stable features and expected to be enabled in a conformant
v1.38 Kubernetes cluster, you can disable the associated feature gates
(`DRAConsumableCapacity` and `DRAFractionalCapacityRange`) in case of
problems. For the design, see
[KEP-5075](https://www.kubernetes.dev/resources/keps/5075/).
-->
[小数容量范围](/zh-cn/docs/concepts/resource-management/dynamic-resource-allocation/capacity-sharing/#fractional-capacity-range)也进阶至 Stable。
它允许容量请求策略有效范围的最小值、最大值和步长使用最多带三位小数的数量值，
例如以半个单位为增量。
尽管这些都是 Stable 特性，并且预期在符合一致性要求的 v1.38 Kubernetes 集群中处于启用状态，
但如果遇到问题，你仍然可以禁用相关的特性门控
（`DRAConsumableCapacity` 和 `DRAFractionalCapacityRange`）。
设计细节请参阅 [KEP-5075](https://www.kubernetes.dev/resources/keps/5075/)。

<!--
## What's Beta in v1.38
-->
## v1.38 中的 Beta 特性 { #whats-beta-in-v1-38 }

<!--
### List-valued device attributes
-->
### 列表类型的设备属性 { #list-type-attributes }

<!--
[List-type device attributes](/docs/concepts/resource-management/dynamic-resource-allocation/dra-api/#list-type-attributes)
let a driver describe a device that belongs to more than one group. For
example, a CPU driver can publish every PCIe root that a CPU is adjacent to.
A `matchAttribute` constraint then requires all selected devices to share at
least one root, and a `distinctAttribute` constraint requires that no two
selected devices share a root. A single value is treated as a one-element
list. If a driver changes an attribute from a single value to a list, CEL
selectors that compare that attribute with `==` must be rewritten to use
`.includes()`. `DRAListTypeAttributes` is enabled by default. For the design,
see [KEP-5491](https://www.kubernetes.dev/resources/keps/5491/).
-->
[列表类型的设备属性](/zh-cn/docs/concepts/resource-management/dynamic-resource-allocation/dra-api/#list-type-attributes)
允许驱动描述同时属于多个分组的设备。
例如，CPU 驱动可以发布与某个 CPU 相邻的所有 PCIe 根节点（PCIe root）。
这样，`matchAttribute` 约束会要求所有被选中的设备至少共享一个根，
而 `distinctAttribute` 约束则要求任意两个被选中的设备都不共享同一个根。
单个值会被视为只有一个元素的列表。
如果驱动把某个属性从单个值改为列表，
那么使用 `==` 比较该属性的通用表达式语言（CEL）选择算符必须改写为使用 `.includes()`。
`DRAListTypeAttributes` 默认启用。
设计细节请参阅 [KEP-5491](https://www.kubernetes.dev/resources/keps/5491/)。

<!--
### Node allocatable resource requests
-->
### 节点可分配资源请求 { #node-allocatable-resource-requests }

<!--
[Node allocatable resource requests](/docs/concepts/resource-management/dynamic-resource-allocation/how-dra-works/#node-allocatable-resources)
let the scheduler and kubelet account for node resources that a DRA
allocation uses. For example, a driver can declare host-memory overhead for
an accelerator. The scheduler takes that memory into account alongside the
Pod's other resource requests when checking whether the Pod fits on a node.
In v1.38, a driver can also account for ephemeral storage, alongside CPU,
memory, and huge pages.
-->
[节点可分配资源请求](/zh-cn/docs/concepts/resource-management/dynamic-resource-allocation/how-dra-works/#node-allocatable-resources)
让调度器和 kubelet 能够把 DRA 分配所使用的节点资源计算在内。
例如，驱动可以为加速器声明主机内存开销。
调度器在检查 Pod 能否放到某个节点上时，
会把这部分内存与 Pod 的其他资源请求一并考虑。
在 v1.38 中，除了 CPU、内存和巨页之外，驱动还可以把临时存储计算在内。

<!--
`DRANodeAllocatableResources` defaults to on for components that run with
`--min-compatibility-version` set to 1.38 or later, and off otherwise.
The kubelet doesn't have that flag, so on nodes you enable the feature gate
explicitly. Make sure the feature gate settings are compatible across your
cluster. The scheduler places Pods that use these devices only on nodes
whose kubelet declares the `DRAExtraNodeAllocatableResources` node feature.
-->
对于运行时将 `--min-compatibility-version` 设置为 1.38 或更高版本的组件，
`DRANodeAllocatableResources` 默认启用，否则默认禁用。
kubelet 没有这个参数，因此在节点上你需要显式启用该特性门控。
请确保整个集群中的特性门控设置相互兼容。
调度器只会把使用这些设备的 Pod 放置到其 kubelet 声明了
`DRAExtraNodeAllocatableResources` 节点特性的节点上。

<!--
If you enabled the Alpha feature in v1.37, recreate Pods that use devices
with `nodeAllocatableResources` after you upgrade. The Pod status field
changed from `.status.nodeAllocatableResourceClaimStatuses` to
`.status.extraNodeAllocatableResources`. For the design, see
[KEP-5517](https://www.kubernetes.dev/resources/keps/5517/).
-->
如果你在 v1.37 中启用了这项 Alpha 特性，
请在升级之后重新创建那些所用设备带有 `nodeAllocatableResources` 的 Pod。
Pod 状态字段已从 `.status.nodeAllocatableResourceClaimStatuses`
变更为 `.status.extraNodeAllocatableResources`。
设计细节请参阅 [KEP-5517](https://www.kubernetes.dev/resources/keps/5517/)。

<!--
### Optional node operations
-->
### 可选节点操作 { #optional-node-operations }

<!--
[Optional node operations](/docs/concepts/resource-management/dynamic-resource-allocation/dra-features/#optional-node-operations)
let a driver indicate that devices in a ResourceSlice can skip kubelet
calls for node-local preparation and cleanup. Set `spec.skipNodeOperations`
to `["*"]` to skip both calls, or to `["NodeUnprepareResources"]` when the
driver needs preparation but no cleanup. The kubelet skips a call only when
all of the driver's allocated devices in a claim skip it. The scheduler
places Pods that use these devices only on nodes whose kubelet declares the
`DRAOptionalNodeOperations` node feature. The `DRAOptionalNodeOperations`
feature gate is enabled by default.
-->
[可选节点操作](/zh-cn/docs/concepts/resource-management/dynamic-resource-allocation/dra-features/#optional-node-operations)
允许驱动表明：对于某个 ResourceSlice 中的设备，
可以跳过 kubelet 为节点本地的准备和清理工作而发起的调用。
将 `spec.skipNodeOperations` 设置为 `["*"]` 可以跳过这两类调用；
如果驱动需要准备但不需要清理，则设置为 `["NodeUnprepareResources"]`。
只有当某个申领中由该驱动分配的所有设备都跳过某个调用时，kubelet 才会跳过该调用。
调度器只会把使用这些设备的 Pod 放置到其 kubelet 声明了
`DRAOptionalNodeOperations` 节点特性的节点上。
`DRAOptionalNodeOperations` 特性门控默认启用。

<!--
This is useful for devices that need no node-local setup, such as
control-plane-managed or fabric and network devices, because you no longer
need to run a node-local DRA plugin DaemonSet on every worker node. For the
design, see [KEP-5945](https://www.kubernetes.dev/resources/keps/5945/).
-->
对于不需要节点本地设置的设备（例如由控制面管理的设备，或交换架构设备和网络设备），
这一特性很有用，因为你不再需要在每个工作节点上运行节点本地的 DRA 插件 DaemonSet。
设计细节请参阅 [KEP-5945](https://www.kubernetes.dev/resources/keps/5945/)。

<!--
### Less scheduler work on ResourceClaim changes
-->
### ResourceClaim 变更时减少调度器的工作量 { #less-scheduler-work-on-resourceclaim-changes }

<!--
The scheduler's [PreQueueingHint extension point](/docs/concepts/scheduling-eviction/scheduling-framework/#prequeueinghint)
graduates to Beta. When a ResourceClaim changes, the DRA scheduler plugin
can narrow requeue work to the Pods that reference the claim, instead of
checking every unschedulable Pod. This reduces scheduler work when many Pods
are waiting to be scheduled. `SchedulerPreQueueingHints` is enabled by
default.
-->
调度器的 [PreQueueingHint 扩展点](/zh-cn/docs/concepts/scheduling-eviction/scheduling-framework/#prequeueinghint)进阶至 Beta。
当某个 ResourceClaim 发生变化时，DRA 调度器插件可以把重新入队的工作范围
缩小到引用该申领的那些 Pod，而不必检查每一个不可调度的 Pod。
在有大量 Pod 等待调度时，这可以减少调度器的工作量。
`SchedulerPreQueueingHints` 默认启用。

<!--
## What's Alpha in v1.38
-->
## v1.38 中的 Alpha 特性 { #whats-alpha-in-v1-38 }

<!--
### Shared consumable capacity across devices
-->
### 跨设备共享的可消耗容量 { #shared-consumable-capacity-across-devices }

<!--
[Shared consumable capacity](/docs/concepts/resource-management/dynamic-resource-allocation/capacity-sharing/#consumable-capacity-shared)
lets allocations of different devices draw from a common budget. Consider
a network adapter that exposes several virtual interfaces backed by a
100 Gb/s link. The driver can represent the link as a shared counter and
map each virtual interface's bandwidth request to it. If one allocation
consumes 30 Gb/s, the scheduler can allocate up to 70 Gb/s more across
the interfaces sharing the link. The scheduler accounts for capacity.
Actual bandwidth enforcement depends on the driver and hardware.
This feature is off by default. To opt in, enable the
`DRASharedConsumableCapacity` feature gate. For the design, see
[KEP-5941](https://www.kubernetes.dev/resources/keps/5941/).
-->
[共享的可消耗容量](/zh-cn/docs/concepts/resource-management/dynamic-resource-allocation/capacity-sharing/#consumable-capacity-shared)
允许不同设备的分配从同一份公共额度中取用。
设想一块网络适配器暴露出若干虚拟接口，这些接口背后是同一条 100 Gb/s 的链路。
驱动可以把这条链路表示为一个共享计数器，并把每个虚拟接口的带宽请求映射到该计数器上。
如果某次分配消耗了 30 Gb/s，
调度器最多还可以在共享这条链路的各个接口之间再分配 70 Gb/s。
调度器负责核算容量。
实际的带宽限制是否生效取决于驱动和硬件。
此特性默认关闭。
如要启用，请打开 `DRASharedConsumableCapacity` 特性门控。
设计细节请参阅 [KEP-5941](https://www.kubernetes.dev/resources/keps/5941/)。

<!--
### Capacity requests for extended resources
-->
### 扩展资源的容量请求 { #capacity-requests-for-extended-resources }

<!--
With [extended resource capacity](/docs/concepts/resource-management/dynamic-resource-allocation/dra-api/#extended-resource-capacity),
operators can set a capacity request on the DeviceClass that backs an
extended resource. For example, this excerpt from a DeviceClass requests
10 shares per allocation:
-->
借助[扩展资源容量](/zh-cn/docs/concepts/resource-management/dynamic-resource-allocation/dra-api/#extended-resource-capacity)，
运维人员可以在为某个扩展资源提供支撑的 DeviceClass 上设置容量请求。
例如，下面这段 DeviceClass 的节选为每次分配请求 10 个份额（share）：

```yaml
spec:
  extendedResourceName: example.com/gpu-share
  extendedResourceRequest:
    capacity:
      requests:
        shares: "10"
```

<!--
A Pod can request `example.com/gpu-share: 2` in its container resources.
When DRA serves the request, the scheduler creates a ResourceClaim for
two device allocations, each requesting 10 shares. The DeviceClass selects
eligible devices, and those devices must advertise the `shares` capacity.
`DRAExtendedResourceCapacity` is off by default and requires
`DRAConsumableCapacity`. For the design, see
[KEP-6406](https://www.kubernetes.dev/resources/keps/6406/).
-->
Pod 可以在其容器资源中请求 `example.com/gpu-share: 2`。
当由 DRA 来满足该请求时，调度器会为两次设备分配创建一个 ResourceClaim，
每次分配请求 10 个份额。
DeviceClass 负责选出符合条件的设备，并且这些设备必须发布 `shares` 容量。
`DRAExtendedResourceCapacity` 默认关闭，并且需要 `DRAConsumableCapacity` 特性门控处于启用状态。
设计细节请参阅 [KEP-6406](https://www.kubernetes.dev/resources/keps/6406/)。

<!--
### Better resource availability reporting
-->
### 更准确的资源可用性报告 { #better-resource-availability-reporting }

<!--
The Alpha [ResourcePoolStatusRequest API](/docs/concepts/resource-management/dynamic-resource-allocation/dra-observability/#resource-pool-status)
reports a point-in-time view of device availability. In v1.38, a device that
is both allocated and tainted counts only as allocated instead of being
subtracted twice, and allocated devices that are missing from the published
ResourceSlices are no longer counted. When a pool is only partly published,
the controller sets a `WaitingForPools` condition, waits up to 15 seconds,
and then writes a final status that marks the incomplete pool, instead of
leaving the request without a status. New warning events and metrics help
operators diagnose incomplete pools and observe request processing.
`DRAResourcePoolStatus` remains off by default. For the design, see
[KEP-5677](https://www.kubernetes.dev/resources/keps/5677/).
-->
Alpha 阶段的 [ResourcePoolStatusRequest API](/zh-cn/docs/concepts/resource-management/dynamic-resource-allocation/dra-observability/#resource-pool-status)
用于报告某一时间点的设备可用性视图。
在 v1.38 中，既已分配又带有污点的设备只会计为已分配，而不会被扣减两次；
已分配但未出现在已发布的 ResourceSlice 中的设备也不再计入。
当某个资源池只发布了一部分时，控制器会设置 `WaitingForPools` 状况，
最多等待 15 秒，然后写入一个标明该资源池不完整的最终状态，
而不是让请求一直没有状态。
新增的警告事件和指标可以帮助运维人员诊断不完整的资源池，并观察请求的处理情况。
`DRAResourcePoolStatus` 仍然默认关闭。
设计细节请参阅 [KEP-5677](https://www.kubernetes.dev/resources/keps/5677/)。

<!--
### DRA preemption
-->
### DRA 抢占 { #dra-preemption }

<!--
[DRA preemption](/docs/concepts/resource-management/dynamic-resource-allocation/dra-features/#preemption) lets the
scheduler preempt a lower-priority Pod to free a device for a higher-priority
Pod. For example, if a batch Pod holds the only GPU that matches a
higher-priority inference Pod's claim, the scheduler can evict the batch Pod
and wait for its ResourceClaim to be deallocated. While the inference Pod
is nominated to the node, the scheduler holds the selected GPU in memory
so that Pods of equal or lower priority cannot take it first.
-->
[DRA 抢占](/zh-cn/docs/concepts/resource-management/dynamic-resource-allocation/dra-features/#preemption)允许调度器抢占优先级较低的 Pod，
以便为优先级较高的 Pod 腾出设备。
例如，如果某个批处理 Pod 占用了唯一一块与高优先级推理 Pod 的申领相匹配的 GPU，
调度器可以驱逐这个批处理 Pod，并等待其 ResourceClaim 被释放。
在推理 Pod 被提名到该节点期间，调度器会在内存中保留所选的 GPU，
使优先级相同或更低的 Pod 无法抢先占用它。

<!--
In Alpha, this applies to exclusively allocated, node-local devices in
Pod-owned ResourceClaims, such as claims created from a
ResourceClaimTemplate. To try it, enable the `DRAPreemption` feature gate.
The gate is off by default. For the design, see
[KEP-5690](https://www.kubernetes.dev/resources/keps/5690/).
-->
在 Alpha 阶段，此特性适用于 Pod 所拥有的 ResourceClaim
（例如基于 ResourceClaimTemplate 创建的申领）中以独占方式分配的节点本地设备。
如要试用，请启用 `DRAPreemption` 特性门控。
该门控默认关闭。
设计细节请参阅 [KEP-5690](https://www.kubernetes.dev/resources/keps/5690/)。

<!--
## Other changes worth checking before you upgrade
-->
## 升级前值得留意的其他变更 { #other-changes-worth-checking-before-you-upgrade }

<!--
- The `DynamicResourceAllocation` feature gate has been removed, and DRA
  is always enabled. Remove the gate from component flags and
  configuration files before you upgrade: setting a feature gate that no
  longer exists is an error.
- The feature gates for device taints and taint rules, partitionable
  devices, and device binding conditions are locked on. Setting a locked
  feature gate to `false` is an error.
- Kubernetes v1.38 changes how the API server handles DeviceTaintRules.
  If you specify an empty selector, the API server accepts it but shows a
  warning, so `kubectl` with `--warnings-as-errors` exits with a non-zero
  code. To deliberately target every device in a DeviceTaintRule, set
  `spec.deviceSelector.all: true`. Omitting the selector matches **no**
  devices. To learn more about
  [device taints and tolerations](/docs/concepts/resource-management/dynamic-resource-allocation/device-taints/#device-taints-and-tolerations),
  which became Stable in v1.37, see the documentation and the
  [v1.37 DRA update](/blog/2026/09/03/kubernetes-v1-37-dra-updates/).
- `NoExecute` eviction now honors a toleration with an empty effect, as
  documented.
- When allocating a mixture of
  [admin access](/docs/concepts/resource-management/dynamic-resource-allocation/dra-api/#admin-access) requests and normal requests for
  a Pod, the admin access requests unintentionally blocked resources needed
  by the normal requests. This is now fixed, so capacity requests in an
  admin access request merely act as filters instead of reducing the
  remaining capacity
  ([#144073](https://github.com/kubernetes/kubernetes/pull/144073),
  [#144115](https://github.com/kubernetes/kubernetes/pull/144115),
  [#144119](https://github.com/kubernetes/kubernetes/pull/144119)).
- The API server rejects some DRA objects that it previously accepted:
  qualified names with more than one slash, per-device node selectors with
  more than one term, negative or invalid capacity requests, and version
  attribute numbers that don't fit into int64. Existing objects can still be
  updated as long as the affected fields are unchanged
  ([#141644](https://github.com/kubernetes/kubernetes/pull/141644),
  [#141213](https://github.com/kubernetes/kubernetes/pull/141213),
  [#143287](https://github.com/kubernetes/kubernetes/pull/143287),
  [#142964](https://github.com/kubernetes/kubernetes/pull/142964)).
- If you use Go to implement a resource driver, the
  [ResourceSlice publishing helper](https://github.com/kubernetes/kubernetes/pull/142218)
  in `k8s.io/dynamic-resource-allocation` now rejects attribute and capacity
  names that repeat the driver's own domain, such as `<driver name>/memory`
  instead of `memory`. Drivers can opt out with
  `kubeletplugin.ValidateQualifiedNames(false)`. Capacity requests in a
  ResourceClaim can use either short or fully qualified names; see
  [kubernetes/kubernetes#142202](https://github.com/kubernetes/kubernetes/pull/142202).
- A [scheduler fix](https://github.com/kubernetes/kubernetes/pull/143450)
  prevents a device already allocated to a ResourceClaim from appearing free
  after `PreBind` fails, which could result in a double allocation. This was
  a regression in v1.37.0.
-->
- `DynamicResourceAllocation` 特性门控已被移除，DRA 始终处于启用状态。
  请在升级之前从组件参数和配置文件中移除该门控：
  设置一个已不存在的特性门控会导致报错。
- 设备污点和污点规则、可分区设备以及设备绑定条件的特性门控已锁定为启用。
  将已锁定的特性门控设置为 `false` 会导致报错。
- Kubernetes v1.38 改变了 API 服务器处理 DeviceTaintRule 的方式。
  如果你指定了空的选择算符，API 服务器会接受它，但会显示一条警告，
  因此带有 `--warnings-as-errors` 的 `kubectl` 会以非零退出码退出。
  如果确实要让某个 DeviceTaintRule 针对所有设备，请设置
  `spec.deviceSelector.all: true`。
  省略选择算符则**不会**匹配任何设备。
  要进一步了解在 v1.37 中进阶至 Stable 的
  [设备污点与容忍度](/zh-cn/docs/concepts/resource-management/dynamic-resource-allocation/device-taints/#device-taints-and-tolerations)，
  请参阅文档以及
  [v1.37 DRA 更新](/zh-cn/blog/2026/09/03/kubernetes-v1-37-dra-updates/)。
- `NoExecute` 驱逐现在会遵从效果（effect）为空的容忍度，与文档所述一致。
- 在为某个 Pod 同时分配
  [管理员访问](/zh-cn/docs/concepts/resource-management/dynamic-resource-allocation/dra-api/#admin-access)请求和普通请求时，
  管理员访问请求曾经会意外地占用普通请求所需的资源。
  这一问题现已修复：管理员访问请求中的容量请求只起过滤作用，
  而不会减少剩余容量
  （[#144073](https://github.com/kubernetes/kubernetes/pull/144073)、
  [#144115](https://github.com/kubernetes/kubernetes/pull/144115)、
  [#144119](https://github.com/kubernetes/kubernetes/pull/144119)）。
- API 服务器现在会拒绝一些以前可以接受的 DRA 对象：
  包含多个斜线的限定名称、包含多个条目（term）的逐设备节点选择算符、
  为负数或无效的容量请求，以及超出 int64 范围的版本类型设备属性。
  只要受影响的字段保持不变，现有对象仍然可以更新
  （[#141644](https://github.com/kubernetes/kubernetes/pull/141644)、
  [#141213](https://github.com/kubernetes/kubernetes/pull/141213)、
  [#143287](https://github.com/kubernetes/kubernetes/pull/143287)、
  [#142964](https://github.com/kubernetes/kubernetes/pull/142964)）。
- 如果你使用 Go 实现资源驱动，`k8s.io/dynamic-resource-allocation` 中的
  [ResourceSlice 发布辅助工具](https://github.com/kubernetes/kubernetes/pull/142218)
  现在会拒绝重复包含驱动自身域名的属性名和容量名，
  例如应写 `memory` 却写成了 `<driver name>/memory`。
  驱动可以通过 `kubeletplugin.ValidateQualifiedNames(false)` 选择不启用此校验。
  ResourceClaim 中的容量请求既可以使用短名称，也可以使用完全限定名称；参见
  [kubernetes/kubernetes#142202](https://github.com/kubernetes/kubernetes/pull/142202)。
- 一项[调度器修复](https://github.com/kubernetes/kubernetes/pull/143450)
  可以防止已分配给某个 ResourceClaim 的设备在 `PreBind` 失败后被视为空闲，
  这种情况原本可能导致重复分配。
  这是 v1.37.0 中引入的一个回归问题。

<!--
## What's next
-->
## 后续计划 { #whats-next }

<!--
These changes give driver authors and operators several ways to describe
sharing. Try partitionable devices when a driver can enumerate the
partitions a device supports, or consumable capacity when workloads need
different amounts of a shareable device. If a workload only uses extended
resource requests today, the new Alpha DeviceClass capacity setting lets you
test sharing without changing how the workload requests the resource.
-->
这些变更为驱动作者和运维人员提供了多种描述共享方式的手段。
如果驱动能够枚举出设备支持的各个分区，可以试试可分区设备；
如果各个工作负载需要从一个可共享的设备中取用不同的量，可以试试可消耗容量。
如果某个工作负载目前只使用扩展资源请求，
那么 DeviceClass 上新的 Alpha 容量设置可以让你在不改变工作负载请求资源方式的情况下测试共享。

<!--
## Getting involved
-->
## 参与其中 { #getting-involved }

<!--
See the [DRA documentation](/docs/concepts/resource-management/dynamic-resource-allocation/)
for examples and configuration. Join the
[WG Device Management Slack channel](https://kubernetes.slack.com/archives/C0409NGC1TK)
and [meetings](https://www.kubernetes.dev/community/community-groups/wg/device-management/#meetings)
to share your experience with these features or contribute to their
documentation and tests.
-->
有关示例和配置，请参阅 [DRA 文档](/zh-cn/docs/concepts/resource-management/dynamic-resource-allocation/)。
欢迎加入设备管理工作组（WG Device Management）的
[Slack 频道](https://kubernetes.slack.com/archives/C0409NGC1TK)
并参加[会议](https://www.kubernetes.dev/community/community-groups/wg/device-management/#meetings)，
分享你使用这些特性的经验，或者为相关文档和测试作出贡献。

<!--
## Acknowledgments
-->
## 致谢 { #acknowledgments }

<!--
The following KEP owners added or promoted a feature in the v1.38 release
(in alphabetical order):
-->
以下 KEP 负责人在 v1.38 版本中新增了特性或推动了特性进阶（按字母顺序排列）：

* Bi Ge ([bgee](https://github.com/bgee))
* [geetasg](https://github.com/geetasg)
* Morten Torkildsen ([mortent](https://github.com/mortent))
* Noureldin ([nmn3m](https://github.com/nmn3m))
* Praveen Krishna ([pravk03](https://github.com/pravk03))
* Sebastian Scheinkman ([SchSeba](https://github.com/SchSeba))
* Shingo Omura ([everpeace](https://github.com/everpeace))
* Shiva Krishna Merla ([shivamerla](https://github.com/shivamerla))
* Sunyanan Choochotkaew ([sunya-ch](https://github.com/sunya-ch))
* Troy Chiu ([troychiu](https://github.com/troychiu))
* Tsubasa Watanabe ([ttsuuubasa](https://github.com/ttsuuubasa))

<!--
This would not have been possible without the reviewers and approvers, and
the release and documentation teams. A huge thanks to everyone else who
helped shape DRA in this release, in ways big and small.
-->
如果没有 Reviewers 和 Approvers，以及发布团队和文档团队，这一切都不可能实现。
也衷心感谢所有以或大或小的方式帮助塑造此版本中 DRA 的其他贡献者。
