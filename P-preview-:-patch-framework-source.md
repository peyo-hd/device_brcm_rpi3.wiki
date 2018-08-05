### Put delay in android.hardware.graphics.allocator
Until android.hardware.graphics.mapper retain the buffer.

Apply following patch under hardware/interfaces.

    graphics/allocator/2.0/utils/hal/include/allocator-hal/2.0/Allocator.h
    @@ line 67 @@ class AllocatorImpl : public Interface {
         hidl_vec<hidl_handle> hidlBuffers(buffers.cbegin(), buffers.cend());
         hidl_cb(Error::NONE, stride, hidlBuffers);
    +    usleep(1000);
         // free the local handles
         mHal->freeBuffers(buffers);


### Patches to fix build failures
external/e2fsprogs
https://android.googlesource.com/platform/external/e2fsprogs/+/019bed178935585d28cf702a8090a5598415312b
https://android.googlesource.com/platform/external/e2fsprogs/+/4a9d5f4211818c70a1b2414e3774197386b7f245

external/f2fs-tools
https://android.googlesource.com/platform/external/f2fs-tools/+/d9853557a25bcf5340c978ea95f2bbb9da18879c

external/fec
https://android.googlesource.com/platform/external/fec/+/9ebca52566ee5b414f6cc74dd7be46610e49286f

external/selinux
https://android.googlesource.com/platform/external/selinux/+/b6ef6eb45c134d51c7b99c3f07832d8ef20b493a


 