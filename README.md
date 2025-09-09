# To-SQL_FineTuning
A project written to finetune Qwen2.5-0.5B-Instruct, to fit the function of transform natural language to SQL codes.

文件介绍：
（注：提到的绝对路径都是服务器上data文件夹下的绝对路径，转用则需要修改；同时，所使用的大模型无法上传，如需使用需自行下载）
Methods：提供了三种处理原始数据的思路方法

DataPrepare.ipynb：用于数据处理准备。第一个block中file_path = '/data/lab/dir/data.json'是我读取源数据的路径，没有上传，测试时需要在本人服务器上跑，或改为实际可用的数据路径
train_message.json：DataPrepare生成的2000条训练数据（已上传，如需测试Q1_DataPrepare生成结果，请先删除）
test_message.json：DataPrepare生成的500条测试数据（已上传，如需测试Q1_DataPrepare生成结果，请先删除）

FineTuning.py：训练模型的代码。
22行的with open("/data/lab/Project2/train_messages.json", "r") as f: 是train_message的绝对路径，已上传，可以直接改为相对路径使用，或根据测试时的具体路径修改使用
37行的local_model_path = "/data/lab/Project2/Qwen2.5-0.5B-Instruct"  是原始模型的绝对路径，没有上传，测试时需要在本人服务器上跑，或改为实际可用的模型路径
此代码运行后会在代码所在文件夹下生成ray_result/Qwen2.5_Trainer文件夹，包含几个checkpoint的文件夹，用于后续评估；以及一个final_model文件夹，保存的是最后一个检查点文件夹。

Evaluate.py：评估模型的代码。
11行的CHECKPOINT_DIR = "/data/lab/Project2/ray_result/Qwen2.5_Trainer"是检查点的绝对保存路径，没有上传，测试时需要在本人服务器上跑，或测试时由FineTuning.py运行后生成，改成对应的生成文件路径后运行
VALIDATION_FILE = "/data/lab/Project2/test_messages.json" 是test_message的绝对路径，已上传，可以直接改为相对路径使用，或根据测试时的具体路径修改使用
ORIGINAL_MODEL_PATH = "/data/lab/Project2/Qwen2.5-0.5B-Instruct"是原始模型的绝对路径，没有上传，测试时需要在本人服务器上跑，或改为实际可用的模型路径

Script.sh：运行两个py文件的脚本。
11行的PYTHON_SCRIPT="FineTuning.py"，EVAL_SCRIPT="evaluate.py"为这两个文件的相对路径，已上传，可以直接使用（保证script和两个文件在同一文件夹下）

Website.py：gradio网页部署大模型可视化的py文件。
9行的model_checkpoint_path = '/data/lab/Project2/final_model' 是final_model文件夹的绝对路径，保存的是最后一个检查点的信息，用于部署模型，没有上传，测试时需要在本人服务器上跑，或测试时由Q1_FineTuning.py运行后生成，改成对应的生成文件路径后运行

Report.pdf：关于整个项目的介绍（第二部分的商业策划不包含在上传的项目内）
PPT.pptx：关于整个项目的介绍（第二部分的商业策划不包含在上传的项目内）
