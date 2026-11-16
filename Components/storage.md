# SigmaOS-storage

**Engine:** `common_lib`  
**Category:** Developer Tools  
**Language:** unknown

Storage component for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-storage

## API surface

- struct `BlockDevice`
- struct `BlockResult`
- struct `IoRequest`
- struct `IoScheduler`
- struct `GptEntry`
- struct `Partition`
- struct `PartitionTable`
- struct `Snapshot`
- struct `SnapshotManager`
- struct `ScsiSenseData`
- struct `SsdBlockDevice`
- struct `NvmeBlockDevice`
- struct `BlockOperationRequest`
- struct `BlockOperationEngine`
- struct `BoundedBlockRequest`
- struct `BoundedBlockDeviceManager`
- struct `SovereignBlockClassifier`
- struct `RecordBlockingEngine`
- struct `DiagramSubBlock`
- struct `SignalBus`
- enum `BlockOp`
- enum `DeviceClass`
- enum `BlockError`
- enum `RequestState`
- enum `ScsiSenseKey`
- enum `ScsiAscQualifier`
- enum `BlockOpCode`
- enum `BlockKind`
- enum `BlockingStrategy`
- enum `BlockRecordStrategy`
- enum `VolumeAttachState`
- enum `CinderVolumeState`
- enum `CinderProvisioningType`
- enum `CinderVolumeType`
- enum `BioCmd`
- enum `GeomClassType`
- enum `ChecksumType`
- enum `BlockType`
- enum `FsFormat`
- enum `DocumentValue`
- trait `BlockOrientedDevice`
- trait `BlockDevice`
- trait `BlockManager`
- trait `PartitionTable`
- trait `BlockCache`
- trait `Volume`
- trait `VolumeManager`
- trait `SnapshotManager`
- fn `access_arc_block()`
- fn `access_block()`
- fn `acquire_nfs_delegation()`
- fn `activate_key_slot()`
- fn `add_dependency()`
- fn `add_document()`
- fn `add_partition()`
- fn `add_pv()`
- fn `add_soft_dependency()`
- fn `add_sub_block()`
- fn `add_volume()`
- fn `align_sector()`
- fn `allocate_aligned_flash_cluster()`
- fn `allocate_block()`
- fn `allocate_cluster_chain()`
- fn `allocate_clusters()`
- fn `allocate_extent()`
- fn `allocate_extent_lockless()`
- fn `allocate_inode()`
- fn `allocate_lockless_block()`
- fn `allocate_mft_record()`
- fn `allocate_parallel()`
- fn `allocate_tiered_extent()`
- fn `anti_forensic_header_backup()`
- fn `append_fast_commit()`
