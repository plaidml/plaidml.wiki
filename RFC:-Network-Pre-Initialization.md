Here's the current (2020-10-08) comp dialect representation of main() from the EDSL C++ double-dot test, just before lowering to LLVMIR:

```
module @double_dot attributes {gpu.container_module, spv.target_env = #spv.target_env<#spv.vce<v1.1, [Kernel, Addresses, Groups, SubgroupDispatch, Int64, Int16, Int8, Float64, Float16], []>, {}>} {
  func @main(%arg0: !comp.device, %arg1: memref<10x20xf32>, %arg2: memref<20x30xf32>, %arg3: memref<30x40xf32>, %arg4: memref<10x40xf32>) {
    %c2 = constant 2 : index
    %c30 = constant 30 : index
    %c10 = constant 10 : index
    %c40 = constant 40 : index
    %c1 = constant 1 : index
    %c8 = constant 8 : index
    %c5 = constant 5 : index
    %0 = alloc() : memref<10x30xf32>
    %1 = comp.create_execenv %arg0 : (!comp.device) -> !comp.execenv<ocl:0,(11)>
    %2 = comp.alloc %1 %0 : (!comp.execenv<ocl:0,(11)>, memref<10x30xf32>) -> memref<10x30xf32, 11>
    %3 = "comp.schedule_func"(%1) ( {
      "gpu.launch_func"(%c5, %c1, %c1, %c1, %c2, %c30, %2) {kernel = @main_kernel::@main_kernel} : (index, index, index, index, index, index, memref<10x30xf32, 11>) -> ()
      "comp.schedule_end"() : () -> ()
    }) : (!comp.execenv<ocl:0,(11)>) -> !comp.event<ocl>
    %4 = comp.schedule_read %0 from %2 on %1 wait for %3 : (memref<10x30xf32>, memref<10x30xf32, 11>, !comp.execenv<ocl:0,(11)>, !comp.event<ocl>) -> !comp.event<ocl>
    comp.wait %4 : !comp.event<ocl>
    comp.dealloc %1 %2 : (!comp.execenv<ocl:0,(11)>, memref<10x30xf32, 11>) -> ()
    %5 = comp.alloc %1 %arg1 : (!comp.execenv<ocl:0,(11)>, memref<10x20xf32>) -> memref<10x20xf32, 11>
    %6 = comp.alloc %1 %arg2 : (!comp.execenv<ocl:0,(11)>, memref<20x30xf32>) -> memref<20x30xf32, 11>
    %7 = comp.alloc %1 %0 : (!comp.execenv<ocl:0,(11)>, memref<10x30xf32>) -> memref<10x30xf32, 11>
    %8 = "comp.schedule_func"(%1) ( {
      "gpu.launch_func"(%c5, %c1, %c1, %c1, %c2, %c30, %5, %6, %7) {kernel = @main_kernel_0::@main_kernel} : (index, index, index, index, index, index, memref<10x20xf32, 11>, memref<20x30xf32, 11>, memref<10x30xf32, 11>) -> ()
      "comp.schedule_end"() : () -> ()
    }) : (!comp.execenv<ocl:0,(11)>) -> !comp.event<ocl>
    %9 = comp.schedule_read %arg1 from %5 on %1 wait for %8 : (memref<10x20xf32>, memref<10x20xf32, 11>, !comp.execenv<ocl:0,(11)>, !comp.event<ocl>) -> !comp.event<ocl>
    %10 = comp.schedule_read %arg2 from %6 on %1 wait for %8 : (memref<20x30xf32>, memref<20x30xf32, 11>, !comp.execenv<ocl:0,(11)>, !comp.event<ocl>) -> !comp.event<ocl>
    %11 = comp.schedule_read %0 from %7 on %1 wait for %8 : (memref<10x30xf32>, memref<10x30xf32, 11>, !comp.execenv<ocl:0,(11)>, !comp.event<ocl>) -> !comp.event<ocl>
    comp.wait %9, %10, %11 : !comp.event<ocl>, !comp.event<ocl>, !comp.event<ocl>
    comp.dealloc %1 %5 : (!comp.execenv<ocl:0,(11)>, memref<10x20xf32, 11>) -> ()
    comp.dealloc %1 %6 : (!comp.execenv<ocl:0,(11)>, memref<20x30xf32, 11>) -> ()
    comp.dealloc %1 %7 : (!comp.execenv<ocl:0,(11)>, memref<10x30xf32, 11>) -> ()
    %12 = comp.alloc %1 %arg4 : (!comp.execenv<ocl:0,(11)>, memref<10x40xf32>) -> memref<10x40xf32, 11>
    %13 = "comp.schedule_func"(%1) ( {
      "gpu.launch_func"(%c10, %c1, %c1, %c1, %c40, %c1, %12) {kernel = @main_kernel_1::@main_kernel} : (index, index, index, index, index, index, memref<10x40xf32, 11>) -> ()
      "comp.schedule_end"() : () -> ()
    }) : (!comp.execenv<ocl:0,(11)>) -> !comp.event<ocl>
    %14 = comp.schedule_read %arg4 from %12 on %1 wait for %13 : (memref<10x40xf32>, memref<10x40xf32, 11>, !comp.execenv<ocl:0,(11)>, !comp.event<ocl>) -> !comp.event<ocl>
    comp.wait %14 : !comp.event<ocl>
    comp.dealloc %1 %12 : (!comp.execenv<ocl:0,(11)>, memref<10x40xf32, 11>) -> ()
    %15 = comp.alloc %1 %arg3 : (!comp.execenv<ocl:0,(11)>, memref<30x40xf32>) -> memref<30x40xf32, 11>
    %16 = comp.alloc %1 %0 : (!comp.execenv<ocl:0,(11)>, memref<10x30xf32>) -> memref<10x30xf32, 11>
    %17 = comp.alloc %1 %arg4 : (!comp.execenv<ocl:0,(11)>, memref<10x40xf32>) -> memref<10x40xf32, 11>
    %18 = "comp.schedule_func"(%1) ( {
      "gpu.launch_func"(%c1, %c1, %c1, %c8, %c5, %c1, %15, %16, %17) {kernel = @main_kernel_2::@main_kernel} : (index, index, index, index, index, index, memref<30x40xf32, 11>, memref<10x30xf32, 11>, memref<10x40xf32, 11>) -> ()
      "comp.schedule_end"() : () -> ()
    }) : (!comp.execenv<ocl:0,(11)>) -> !comp.event<ocl>
    %19 = comp.schedule_read %arg3 from %15 on %1 wait for %18 : (memref<30x40xf32>, memref<30x40xf32, 11>, !comp.execenv<ocl:0,(11)>, !comp.event<ocl>) -> !comp.event<ocl>
    %20 = comp.schedule_read %0 from %16 on %1 wait for %18 : (memref<10x30xf32>, memref<10x30xf32, 11>, !comp.execenv<ocl:0,(11)>, !comp.event<ocl>) -> !comp.event<ocl>
    %21 = comp.schedule_read %arg4 from %17 on %1 wait for %18 : (memref<10x40xf32>, memref<10x40xf32, 11>, !comp.execenv<ocl:0,(11)>, !comp.event<ocl>) -> !comp.event<ocl>
    comp.wait %19, %20, %21 : !comp.event<ocl>, !comp.event<ocl>, !comp.event<ocl>
    comp.dealloc %1 %15 : (!comp.execenv<ocl:0,(11)>, memref<30x40xf32, 11>) -> ()
    comp.dealloc %1 %16 : (!comp.execenv<ocl:0,(11)>, memref<10x30xf32, 11>) -> ()
    comp.dealloc %1 %17 : (!comp.execenv<ocl:0,(11)>, memref<10x40xf32, 11>) -> ()
    comp.destroy_execenv %1 : !comp.execenv<ocl:0,(11)>
    return
  }
}
```

This could be made a bit faster by pre-creating resources, e.g. compiling kernels and loading them onto the device.

So: our goal is to optimize execution of a network like this by splitting `main()` into three functions:
* `Network* plaidml_init(Device*)` &mdash; resource setup phase
* `void plaidml_execute(Network*, void** descriptors)` &mdash; executes the network (possibly multiple times)
* `void plaidml_fini(Network*)` &mdash; resource teardown phase

We want to perform this optimization at the comp dialect:
* At the comp dialect, we have semantic information about the resources used by the network, making it straightforward
  to move setup and teardown as appropriate; the next lowering after comp is to transform the code to LLVMIR, at which
  point the semantic information's been lost.
* If we perform these optimizations at the comp dialect, we get their benefit for all devices that use comp.

There are a few steps to this optimization:

1. Define an abstraction that allows us to carry information from setup to main and teardown.
    * Since we already have a reified execution environment, we can extend it to serve as a logical container for kernels and memory allocations, which gets us everything we need.
    * So: logically, an execution environment will contain a list of kernels, and a list of memory allocations; we can reference objects by their corresponding index.

1. Move the execution environment setup and teardown out of `main()`, reusing it for multiple executions.

1. Split kernel creation from kernel use.
    * We can't use `gpu.launch_func`, since it requires a kernel as input.  We can instead define a pair of new operations, and lower `gpu.launch_func` into them:
        * `comp.create_kernel` &mdash; create a kernel
        * `comp.launch_kernel` &mdash; launch a kernel

        Note that we do not need or want to reify a `!comp.kernel` type for this, since we're going to use the
        exeecution environment as an opaque container.  Instead, these operations should take an execution environment and a kernel index.

        Also, note that we're not defining a kernel deletion operation.  Instead, we're going to require that the execution environment logically keep track of the kernels it references, and automatically delete them.

1. Remove `comp.schedule_func` and `comp.schedule_end`
    * `comp.schedule_func` is useful as a wrapper around `gpu.launch_func`, but if we lower to `comp.launch_kernel` instead, we don't need the wrapper.

1. Move kernel creation into the setup phase.

1. De-duplicate identical kernels.

1. Replace the copy-from-existing-alloc semantics of `comp.alloc` with explicit `comp.schedule_write` calls.
    * Make sure to elide `comp.schedule_write` when we know the contents of the existing memref.

1. Modify `comp.alloc` and `comp.dealloc` to operate on indices within the execution environment, and add `comp.getalloc` to turn an `index` into a `memref`.

1. Modify the execution environment to automatically keep track of what's been allocated, so that it can be automatically cleaned up at teardown instead of requiring an explicit deallocation call.

1. Move the existing `comp.alloc` calls into the setup phase, and remove the existing trailing `comp.dealloc` calls.

The result of these transformations for the above code might look something like this:

```
module @double_dot attributes {gpu.container_module, spv.target_env = #spv.target_env<#spv.vce<v1.1, [Kernel, Addresses, Groups, SubgroupDispatch, Int64, Int16, Int8, Float64, Float16], []>, {}>} {
  func @plaidml_init(%arg0: !comp.device) -> !comp.execenv<ocl:0,(11)> {
    %0 = comp.create_execenv %arg0 : (!comp.device) -> !comp.execenv<ocl:0,(11)>
    comp.create_kernel %0 {kernel = @main_kernel::@main_kernel, kidx = 0}: (!comp.execenv<ocl:0,(11)>, index)
    comp.create_kernel %0 {kernel = @main_kernel_0::@main_kernel, kidx = 1}: (!comp.execenv<ocl:0,(11)>, index)
    comp.create_kernel %0 {kernel = @main_kernel_1::@main_kernel, kidx = 2}: (!comp.execenv<ocl:0,(11)>, index)
    comp.create_kernel %0 {kernel = @main_kernel_2::@main_kernel, kidx = 3}: (!comp.execenv<ocl:0,(11)>, index)
    %1 = comp.alloc %0 {midx = 0}: !comp.execenv<ocl:0,(11)> -> memref<10x30xf32, 11>
    %2 = comp.alloc %0 {midx = 1}: !comp.execenv<ocl:0,(11)> -> memref<10x20xf32, 11>
    %3 = comp.alloc %0 {midx = 2}: !comp.execenv<ocl:0,(11)> -> memref<20x30xf32, 11>
    %4 = comp.alloc %0 {midx = 3}: !comp.execenv<ocl:0,(11)> -> memref<10x30xf32, 11>
    %5 = comp.alloc %0 {midx = 4}: !comp.execenv<ocl:0,(11)> -> memref<10x40xf32, 11>
    %6 = comp.alloc %0 {midx = 5}: !comp.execenv<ocl:0,(11)> -> memref<30x40xf32, 11>
    %7 = comp.alloc %0 {midx = 6}: !comp.execenv<ocl:0,(11)> -> memref<10x30xf32, 11>
    %8 = comp.alloc %0 {midx = 7}: !comp.execenv<ocl:0,(11)> -> memref<10x40xf32, 11>
    return %0 : !comp.execenv<ocl:0,(11)>
  }
  func @plaidml_execute(%arg0: !comp.execenv<ocl:0,(11)>, %arg1: memref<10x20xf32>, %arg2: memref<20x30xf32>, %arg3: memref<30x40xf32>, %arg4: memref<10x40xf32>) {
    %c2 = constant 2 : index
    %c30 = constant 30 : index
    %c10 = constant 10 : index
    %c40 = constant 40 : index
    %c1 = constant 1 : index
    %c8 = constant 8 : index
    %c5 = constant 5 : index
    %0 = alloc() : memref<10x30xf32>
    %2 = comp.get_alloc %arg0 {midx = 0} : !comp.execenv<ocl:0,(11)> -> memref<10x30xf32, 11>
    %3 = comp.launch_kernel %arg0 (%c5, %c1, %c1) (%c1, %c2, %c30) %2 {kidx = 0} : (!comp.execenv<ocl:0,(11)>, index, index, index, index, index, index, memref<10x30xf32, 11>) -> !comp.event<ocl>
    %4 = comp.schedule_read %0 from %2 on %arg0 wait for %3 : (memref<10x30xf32>, memref<10x30xf32, 11>, !comp.execenv<ocl:0,(11)>, !comp.event<ocl>) -> !comp.event<ocl>
    comp.wait %4 : !comp.event<ocl>
    %5 = comp.get_alloc %arg0 {midx = 1} : !comp.execenv<ocl:0,(11)> -> memref<10x20xf32, 11>
    %6 = comp.schedule_write %arg1 to %5 on %arg0 : (!comp.execenv<ocl:0,(11)>, memref<10x20xf32>, memref<10x20xf32>) -> !comp.event<ocl>
    %7 = comp.get_alloc %arg0 {midx = 2} : !comp.execenv<ocl:0,(11)> -> memref<20x30xf32, 11>
    %8 = comp.schedule_write %arg2 to %7 on %arg0 : (!comp.execenv<ocl:0,(11)>, memref<20x30xf32>, memref<20x30xf32>) -> !comp.event<ocl>
    %9 = comp.get_alloc %arg0 {midx = 3} : !comp.execenv<ocl:0,(11)> -> memref<10x30xf32, 11>
    %10 = comp.schedule_write %0 to %9 on %arg0 : (!comp.execenv<ocl:0,(11)>, memref<10x30xf32>, memref<10x30xf32>) -> !comp.event<ocl>
    comp.wait %6, %8, %10 : !comp.event<ocl>, !comp.event<ocl>, !comp.event<ocl>
    %11 = comp.launch_kernel %arg0 (%c5, %c1, %c1) (%c1, %c2, %c30) %5, %7, %9 {kidx = 1} : (!comp.execenv<ocl:0,(11)>, index, index, index, index, index, index, memref<10x20xf32, 11>, memref<20x30xf32, 11>, memref<10x30xf32, 11>) -> !comp.event<ocl>
    %12 = comp.schedule_read %arg1 from %5 on %arg0 wait for %11 : (memref<10x20xf32>, memref<10x20xf32, 11>, !comp.execenv<ocl:0,(11)>, !comp.event<ocl>) -> !comp.event<ocl>
    %13 = comp.schedule_read %arg2 from %7 on %arg0 wait for %11 : (memref<20x30xf32>, memref<20x30xf32, 11>, !comp.execenv<ocl:0,(11)>, !comp.event<ocl>) -> !comp.event<ocl>
    %14 = comp.schedule_read %0 from %9 on %arg0 wait for %11 : (memref<10x30xf32>, memref<10x30xf32, 11>, !comp.execenv<ocl:0,(11)>, !comp.event<ocl>) -> !comp.event<ocl>
    comp.wait %12, %13, %14 : !comp.event<ocl>, !comp.event<ocl>, !comp.event<ocl>
    %15 = comp.get_alloc %arg0 {midx = 4} : !comp.execenv<ocl:0,(11)> -> memref<10x40xf32, 11>
    %16 = comp.launch_kernel %arg0 (%c10, %c1, %c1) (%c1, %c40, %c1) %12 {kidx = 2} : (!comp.execenv<ocl:0,(11)>, index, index, index, index, index, index, memref<10x40xf32, 11>) -> !comp.event<ocl>
    %17 = comp.schedule_read %arg4 from %15 on %arg0 wait for %16 : (memref<10x40xf32>, memref<10x40xf32, 11>, !comp.execenv<ocl:0,(11)>, !comp.event<ocl>) -> !comp.event<ocl>
    comp.wait %17 : !comp.event<ocl>
    %18 = comp.get_alloc %arg0 {midx = 5} : !comp.execenv<ocl:0,(11)> -> memref<30x40xf32, 11>
    %19 = comp.schedule_write %arg3 to %18 on %arg0 : (!comp.execenv<ocl:0,(11)>, memref<30x40xf32>, memref<30x40xf32>) -> !comp.event<ocl>
    %20 = comp.get_alloc %arg0 {midx = 6} : !comp.execenv<ocl:0,(11)> -> memref<10x30xf32, 11>
    %21 = comp.schedule_write %0 to %20 on %arg0 : (!comp.execenv<ocl:0,(11)>, memref<10x30xf32>, memref<10x30xf32>) -> !comp.event<ocl>
    %22 = comp.get_alloc %arg0 {midx = 7} : !comp.execenv<ocl:0,(11)> -> memref<10x40xf32, 11>
    %23 = comp.schedule_write %arg4 to %22 on %arg0 : (!comp.execenv<ocl:0,(11)>, memref<10x40xf32>, memref<10x40xf32>) -> !comp.event<ocl>
    comp.wait %19, %21, %23 : !comp.event<ocl>, !comp.event<ocl>, !comp.event<ocl>
    %24 = comp.launch_kernel %arg0 (%c1, %c1, %c1) (%c8, %c5, %c1) %18 %20 %22 {kidx = 3} : (!comp.execenv<ocl:0,(11)>, index, index, index, index, index, index, memref<30x40xf32, 11>, memref<10x30xf32, 11>, memref<10x40xf32, 11>) -> !comp.event<ocl>
    %25 = comp.schedule_read %arg3 from %18 on %arg0 wait for %24 : (memref<30x40xf32>, memref<30x40xf32, 11>, !comp.execenv<ocl:0,(11)>, !comp.event<ocl>) -> !comp.event<ocl>
    %26 = comp.schedule_read %0 from %20 on %arg0 wait for %24 : (memref<10x30xf32>, memref<10x30xf32, 11>, !comp.execenv<ocl:0,(11)>, !comp.event<ocl>) -> !comp.event<ocl>
    %27 = comp.schedule_read %arg4 from %22 on %arg0 wait for %24 : (memref<10x40xf32>, memref<10x40xf32, 11>, !comp.execenv<ocl:0,(11)>, !comp.event<ocl>) -> !comp.event<ocl>
    comp.wait %25, %26, %27 : !comp.event<ocl>, !comp.event<ocl>, !comp.event<ocl>
    return
  }
  func @plaidml_fini(%arg0: !comp.execenv<ocl:0,(11)>) {
    comp.destroy_execenv %arg0 : !comp.execenv<ocl:0,(11)>
    return
  }
}
```

Notes:

  * This was hand-written; please excuse any errors that may have crept in.

  * We're currently assuming that the generated code will assume that newly-allocated buffers have no particular
    contents.  If this assumption proves to be incorrect (&implies; if the generated code is expecting zeroed allocations), we
    may need to insert zeroing calls.  This is probably best accomplished with a new `comp.zero` operation, which can be
    optimized as it's lowered (e.g. to `clEnqueueFillBuffer()`).

In the future, we may implement a few more bits of functionality:

  * We considered making the kernels within the execution environment well-typed in MLIR, by adding them as type
    parameters to the execution enqvironment type.  At this point, we don't feel this is necessary: if we choose to, we
    can perform type checking by looking at the global uses of the execution environment's kernels.

  * We considered adding constant folding, but decided to defer it for now (do note how this could be used to optimize
    the code above a bit).

      * Adding constant folding is fairly straightforward: we can move constant buffers from being execution-phase
        parameters to being setup-phase parameters, and then move operations that don't depend on IO buffers to the
        setup phase.

      * Note that it's important to be careful about fusing constant-input kernels with non-constant-input kernels; it
        may be useful to forego this optimization of the network runs faster by evaluating the constant-input kernels
        during setup.

  * We considered adding arena allocation to the comp dialect, but decided to defer it for now.

  * We considered implementing memory reuse, but that's probably best deferred until after arena allocation.

  * We considered separating kernel reuse from memory reuse, so that the caller could run multiple instances of a single
    network in parallel (sharing kernel code), but decided to defer it for now.

  * The generated code definitely needs an IO cleanup pass, but that's separate from the optimizations currently under
    discussion.  But it's interesting to note that the IO cleanup pass is more obviously necessary and easier to write
    when `comp.schedule_write` is broken out explicitly.

  * It's probably also worth moving host-side allocations into the execution environment&mdash;most of these should be
    elided, but we may need to preserve some spill/fill operations to fit within device memory constraints.

  * The generated code also needs a pass to combine waits and downstream operations that are depending on those waits.
