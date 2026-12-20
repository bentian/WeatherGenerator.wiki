Switch to branch `private-config` and follow the instructions below:

## Add environment variables

Add environment variables below to `~/.bashrc`, and then restart `bash` to apply to current login.

```
# Dummy path to be non-null
export WEATHERGEN_PRIVATE_REPO_PATH=/tmp

# Update with your path/to/private_config
export WEATHERGEN_PRIVATE_CONF=~/WeatherGenerator/heatsense_private_config.yml
```

## Update paths in `heatsense_private_config.yml`

- `path_shared_working_dir`: path to runs folder 
- `data_paths`: path to parent folder of zarr

## Run training

Enter `uv run train --config <path/to/config>` and you should see logs like:

```
[bentian1@25a-lgn02 WeatherGenerator]$ uv run train --config config/config_level2.yml

Logging set up. Logs are in /home/bentian1/workspace/wegen/runs/logs/oztqol36
DDP initialization: rank=0, world_size=1
Reading streams from /home/bentian1/workspace/wegen/WeatherGenerator/config/streams/level2
Discover stream configs: /home/bentian1/workspace/wegen/WeatherGenerator/config/streams/level2/era5.yml, /home/bentian1/workspace/wegen/WeatherGenerator/config/streams/level2/smap.yml, /home/bentian1/workspace/wegen/WeatherGenerator/config/streams/level2/tw-obs.yml
Loaded stream config: ERA5 from file /home/bentian1/workspace/wegen/WeatherGenerator/config/streams/level2/era5.yml
Loaded stream config: SMAP from file /home/bentian1/workspace/wegen/WeatherGenerator/config/streams/level2/smap.yml
Loaded stream config: TW_OBS from file /home/bentian1/workspace/wegen/WeatherGenerator/config/streams/level2/tw-obs.yml
TimeWindowHandler: start=2016-01-01T00:00:00.000000000, end=2017-12-31T00:00:00.000000000, len=24:00:00, step=24:00:00
There are only 729 available_samples, samples_per_mini_epoch reduced to 729 to avoid repeating data. Set repeat_data_in_mini_epoch to True if this is undesired.
Opening dataset with type: anemoi from stream config ERA5.
No 'constant_fields' attribute in /home/bentian1/workspace/wegen/zarr/anemoi_era5_201601-201812_1D.zarr, computing them
No channel for ERA5 for target.
ERA5: source channels: ['t2m', 'z_500', 'v_850', 'u_850', 't_850', 'q_850']
ERA5: target channels: []
ERA5: geoinfo channels: []
Opening dataset with type: anemoi from stream config SMAP.
No 'constant_fields' attribute in /home/bentian1/workspace/wegen/zarr/anemoi_smap_201601-201812_1D.zarr, computing them
No channel for SMAP for target.
SMAP: source channels: ['smap']
SMAP: target channels: []
SMAP: geoinfo channels: []
Opening dataset with type: anemoi from stream config TW_OBS.
No channel for TW_OBS for source.
No 'constant_fields' attribute in /home/bentian1/workspace/wegen/zarr/anemoi_tw-obs_201601-201812_1D.zarr, computing them
TW_OBS: source channels: []
TW_OBS: target channels: ['tavg']
TW_OBS: geoinfo channels: []
TimeWindowHandler: start=2018-01-01T00:00:00.000000000, end=2018-12-31T00:00:00.000000000, len=24:00:00, step=24:00:00
Sufficient available samples in the time range specified
Opening dataset with type: anemoi from stream config ERA5.
No 'constant_fields' attribute in /home/bentian1/workspace/wegen/zarr/anemoi_era5_201601-201812_1D.zarr, computing them
No channel for ERA5 for target.
ERA5: source channels: ['t2m', 'z_500', 'v_850', 'u_850', 't_850', 'q_850']
ERA5: target channels: []
ERA5: geoinfo channels: []
Opening dataset with type: anemoi from stream config SMAP.
No 'constant_fields' attribute in /home/bentian1/workspace/wegen/zarr/anemoi_smap_201601-201812_1D.zarr, computing them
No channel for SMAP for target.
SMAP: source channels: ['smap']
SMAP: target channels: []
SMAP: geoinfo channels: []
Opening dataset with type: anemoi from stream config TW_OBS.
No channel for TW_OBS for source.
No 'constant_fields' attribute in /home/bentian1/workspace/wegen/zarr/anemoi_tw-obs_201601-201812_1D.zarr, computing them
TW_OBS: source channels: []
TW_OBS: target channels: ['tavg']
TW_OBS: geoinfo channels: []
TW_OBS :: coord embed: :: [256, 256, 256]
Trainable parameter summary:
  encoder: 128,514,807 / 128,514,807 trainable (100.0%)
  forecast_engine: 201,388,032 / 201,388,032 trainable (100.0%)
  embed_target_coords: 26,880 / 26,880 trainable (100.0%)
  target_token_engines: 4,969,840 / 4,969,840 trainable (100.0%)
  pred_heads: 257 / 257 trainable (100.0%)
  total: 334,899,816 / 334,899,816 trainable (100.0%)
TW_OBS :: coord embed: :: [256, 256, 256]
Trainable parameter summary:
  encoder: 128,514,807 / 128,514,807 trainable (100.0%)
  forecast_engine: 201,388,032 / 201,388,032 trainable (100.0%)
  embed_target_coords: 26,880 / 26,880 trainable (100.0%)
  target_token_engines: 4,969,840 / 4,969,840 trainable (100.0%)
  pred_heads: 257 / 257 trainable (100.0%)
  total: 334,899,816 / 334,899,816 trainable (100.0%)
-----------------
Total number of trainable parameters: 334,899,816
Number of parameters:
  Embedding networks:
    ERA5 : 1,323,262
    SMAP : 1,319,417
    TW_OBS : 0
 Local assimilation engine: 16,787,456
 Local-global adapter: 41,953,280
 Learnable spatial queries: 2,048
 Query Aggregation engine: 0
 Global assimilation engine: 67,129,344
 Latent prediction heads and pre-norm: 0
 Forecast engine: 201,388,032
 coordinate embedding, prediction networks and prediction heads:
   ERA5 : 0 / 0 / 0
   SMAP : 0 / 0 / 0
   TW_OBS : 26,880 / 4,969,840 / 257
-----------------
latent_noise_kl_weight : 0.0
latent_noise_gamma : 2.0
latent_noise_use_additive_noise : False
latent_noise_deterministic_latents : True
latent_noise_saturate_encodings : 5
embed_unembed_mode : block
embed_dropout_rate : 0.1
ae_local_dim_embed : 1024
ae_local_num_blocks : 2
ae_local_num_heads : 16
ae_local_dropout_rate : 0.1
ae_local_with_qk_lnorm : True
ae_local_num_queries : 1
ae_local_queries_per_cell : False
ae_adapter_num_heads : 16
ae_adapter_embed : 128
ae_adapter_with_qk_lnorm : True
ae_adapter_with_residual : True
ae_adapter_dropout_rate : 0.1
ae_global_dim_embed : 2048
ae_global_num_blocks : 2
ae_global_num_heads : 32
ae_global_dropout_rate : 0.1
ae_global_with_qk_lnorm : True
ae_global_att_dense_rate : 1.0
ae_global_block_factor : 64
ae_global_mlp_hidden_factor : 2
ae_global_trailing_layer_norm : False
ae_aggregation_num_blocks : 0
ae_aggregation_num_heads : 32
ae_aggregation_dropout_rate : 0.1
ae_aggregation_with_qk_lnorm : True
ae_aggregation_att_dense_rate : 1.0
ae_aggregation_block_factor : 64
ae_aggregation_mlp_hidden_factor : 2
decoder_type : PerceiverIOCoordConditioning
pred_adapter_kv : False
pred_self_attention : True
pred_dyadic_dims : False
pred_mlp_adaln : True
pred_dropout_rate : 0.1
fe_num_blocks : 6
fe_num_heads : 16
fe_dropout_rate : 0.1
fe_with_qk_lnorm : True
fe_layer_norm_after_blocks : []
fe_impute_latent_noise_std : 0.0
forecast_att_dense_rate : 1.0
num_class_tokens : 0
num_register_tokens : 0
healpix_level : 5
rope_2D : False
fe_rope_2D : None
rope_2D_coord_scale : 30.0
rope_2D_base : 10000.0
pe_global_latlon : False
with_mixed_precision : True
with_flash_attention : True
compile_model : False
compile_decoder : False
with_fsdp : True
attention_dtype : bf16
mixed_precision_dtype : bf16
mlp_norm_eps : 1e-05
norm_eps : 0.0001
freeze_modules :
load_chkpt : {}
norm_type : LayerNorm
qk_norm_type : None
streams_directory : ./config/streams/level2/
  type : anemoi  stream_id : 0  filenames : ['anemoi_era5_201601-201812_1D.zarr']  loss_weight : 1.0  source : ['z_500', 't_850', 'q_850', 'u_850', 'v_850', 't2m']  target : []  forcing : True  diagnostic : False  frequency : 24:00:00  token_size : 8  tokenize_spacetime : True  max_num_targets : -1  embed : {'net': 'transformer', 'num_tokens': 1, 'num_heads': 8, 'dim_embed': 256, 'num_blocks': 2}  embed_target_coords : {'net': 'linear', 'dim_embed': 256}  target_readout : {'num_layers': 2, 'num_heads': 4}  pred_head : {'ens_size': 1, 'num_layers': 1}  name : ERA5  data_paths : ['/home/bentian1/workspace/wegen/zarr']  train_source_channels : ['t2m', 'z_500', 'v_850', 'u_850', 't_850', 'q_850']  train_target_channels : []  target_channel_weights : []  val_source_channels : ['t2m', 'z_500', 'v_850', 'u_850', 't_850', 'q_850']  val_target_channels : []  type : anemoi  stream_id : 1  filenames : ['anemoi_smap_201601-201812_1D.zarr']  loss_weight : 1.0  source : ['smap']  target : []  forcing : True  diagnostic : False  frequency : 24:00:00  token_size : 8  tokenize_spacetime : True  max_num_targets : -1  embed : {'net': 'transformer', 'num_tokens': 1, 'num_heads': 8, 'dim_embed': 256, 'num_blocks': 2}  embed_target_coords : {'net': 'linear', 'dim_embed': 256}  target_readout : {'num_layers': 2, 'num_heads': 4}  pred_head : {'ens_size': 1, 'num_layers': 1}  name : SMAP  data_paths : ['/home/bentian1/workspace/wegen/zarr']  train_source_channels : ['smap']  train_target_channels : []  target_channel_weights : []  val_source_channels : ['smap']  val_target_channels : []  type : anemoi  stream_id : 1  filenames : ['anemoi_tw-obs_201601-201812_1D.zarr']  loss_weight : 1.0  source : []  target : ['tavg']  forcing : False  diagnostic : True  frequency : 24:00:00  token_size : 8  tokenize_spacetime : True  max_num_targets : -1  embed : {'net': 'transformer', 'num_tokens': 1, 'num_heads': 8, 'dim_embed': 256, 'num_blocks': 2}  embed_target_coords : {'net': 'linear', 'dim_embed': 256}  target_readout : {'num_layers': 2, 'num_heads': 4}  pred_head : {'ens_size': 1, 'num_layers': 1}  name : TW_OBS  data_paths : ['/home/bentian1/workspace/wegen/zarr']  train_source_channels : []  train_target_channels : ['tavg']  target_channel_weights : [1.0]  val_source_channels : []  val_target_channels : ['tavg']zarr_store : zip
general : {'istep': 0, 'rank': '???', 'world_size': '???', 'multiprocessing_method': 'fork', 'desc': '', 'run_id': 'oztqol36', 'run_history': []}
train_logging : {'terminal': 10, 'metrics': 20, 'checkpoint': 250, 'log_grad_norms': False}
data_loading : {'num_workers': 12, 'rng_seed': 1797739144, 'repeat_data_in_mini_epoch': False, 'memory_pinning': True}
training_config : {'training_mode': ['masking'], 'num_mini_epochs': 16, 'samples_per_mini_epoch': 4096, 'shuffle': False, 'start_date': '2016-01-01T00:00', 'end_date': '2017-12-31T00:00', 'time_window_step': '24:00:00', 'time_window_len': '24:00:00', 'learning_rate_scheduling': {'lr_start': 1e-06, 'lr_max': 5e-05, 'lr_final_decay': 1e-06, 'lr_final': 0.0, 'num_steps_warmup': 512, 'num_steps_cooldown': 512, 'policy_warmup': 'cosine', 'policy_decay': 'constant', 'policy_cooldown': 'linear', 'parallel_scaling_policy': 'sqrt', 'cycle_momentum': False}, 'optimizer': {'grad_clip': 1.0, 'weight_decay': 0.1, 'log_grad_norms': False, 'adamw': {'beta1': 0.975, 'beta2': 0.9875, 'eps': 2e-08}}, 'losses': {'physical': {'type': 'LossPhysical', 'loss_fcts': {'mse': {}}}}, 'model_input': {'forecasting': {'masking_strategy': 'forecast'}}, 'forecast': {'time_step': 86400, 'num_steps': 0, 'offset': 0, 'policy': 'fixed'}}
validation_config : {'samples_per_mini_epoch': 256, 'shuffle': False, 'start_date': '2018-01-01T00:00', 'end_date': '2018-12-31T00:00', 'validate_with_ema': {'enabled': True, 'ema_ramp_up_ratio': 0.09, 'ema_halflife_in_thousands': 0.001}, 'output': {'num_samples': 0, 'normalized_samples': False, 'streams': None}, 'validate_before_training': False}
wgtags : {'org': None, 'issue': None, 'exp': None, 'grid': None}
from_run_id : None
path_shared_working_dir : /home/bentian1/workspace/wegen/runs
data_paths : ['/home/bentian1/workspace/wegen/zarr']
ae_local_max_tokens_per_cell : 128
stage : train
world_size : 1
rank : 0
local_rank : 0
with_ddp : False
world_size_original : 1

Mini_epoch 0 of 16: train.
0::0 : dataset [0,720) : [0,60)
0::1 : dataset [0,720) : [60,120)
iter_start=0, iter_end=60, len=720
iter_start=60, iter_end=120, len=720
0::2 : dataset [0,720) : [120,180)
iter_start=120, iter_end=180, len=720
0::3 : dataset [0,720) : [180,240)
iter_start=180, iter_end=240, len=720
Sufficient available samples in the time range specified
Sufficient available samples in the time range specified
0::4 : dataset [0,720) : [240,300)
iter_start=240, iter_end=300, len=720
Sufficient available samples in the time range specified
0::5 : dataset [0,720) : [300,360)
0::6 : dataset [0,720) : [360,420)
iter_start=300, iter_end=360, len=720
Sufficient available samples in the time range specified
iter_start=360, iter_end=420, len=720
Sufficient available samples in the time range specified
0::7 : dataset [0,720) : [420,480)
0::8 : dataset [0,720) : [480,540)
iter_start=420, iter_end=480, len=720
Sufficient available samples in the time range specified
iter_start=480, iter_end=540, len=720
Sufficient available samples in the time range specified
0::9 : dataset [0,720) : [540,600)
iter_start=540, iter_end=600, len=720
Sufficient available samples in the time range specified
Sufficient available samples in the time range specified
0::10 : dataset [0,720) : [600,660)
Sufficient available samples in the time range specified
iter_start=600, iter_end=660, len=720
Sufficient available samples in the time range specified
0::11 : dataset [0,720) : [660,720)
iter_start=660, iter_end=720, len=720
Sufficient available samples in the time range specified
000 : 00010/00720 : 000010 : loss = 3.6390E-01 (lr=1.06E-06, s/sec=0.650)

LossPhysical.TW_OBS.mse.avg : 3.6390E-01
LossPhysical.loss_avg : 3.6390E-01


000 : 00020/00720 : 000020 : loss = 3.3592E-01 (lr=1.20E-06, s/sec=1.268)

LossPhysical.TW_OBS.mse.avg : 3.3592E-01
LossPhysical.loss_avg : 3.3592E-01


000 : 00030/00720 : 000030 : loss = 2.7049E-01 (lr=1.44E-06, s/sec=1.191)

LossPhysical.TW_OBS.mse.avg : 2.7049E-01
LossPhysical.loss_avg : 2.7049E-01

...
```
