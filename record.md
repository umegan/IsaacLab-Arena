export DATASET_DIR="/workspaces/isaaclab_arena/output"

LIVESTREAM=2 python isaaclab_arena/scripts/record_demos.py \  
  --device cpu \  
  --enable_cameras \  
  --dataset_file /workspaces/isaaclab_arena/output/franka_pick_place_recorded.hdf5 \  
  --num_demos 10 \  
  --num_success_steps 2 \  
  kitchen_pick_and_place \  
  --embodiment franka \  
  --teleop_device keyboard


  LIVESTREAM=2 python isaaclab_arena/scripts/record_demos.py --device cpu --num_demos 10 --dataset_file /workspaces/isaaclab_arena/output/franka_pick_place_recorded.hdf5  --enable_cameras kitchen_pick_and_place  --teleop_device keyboard

# Packing Table Environment
LIVESTREAM=2 python isaaclab_arena/scripts/record_demos.py \
  --device cpu \
  --enable_cameras \
  --dataset_file /workspaces/isaaclab_arena/output/packing_table_pick_place_recorded.hdf5 \
  --num_demos 10 \
  --num_success_steps 2 \
  packing_table_pick_and_place \
  --embodiment franka \
  --teleop_device keyboard
