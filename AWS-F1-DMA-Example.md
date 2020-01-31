This example uses the PipelineC Amazon Machine Image (AMI). It is based on the Amazon's FPGA Developer AMI. This is the fastest way to run both the PipelineC tool and the AWS F1 build process. However, the [PipelineC tool can also be run locally](https://github.com/JulianKemmerer/PipelineC/wiki/Running-the-Tool) and its outputs copied to the AWS instance.

Start an F1 instance of the PipelineC AMI. [Instructions for starting an F1 instance](https://github.com/aws/aws-fpga/blob/master/README.md#gettingstarted) are provided by Amazon.

This FPGA design is based off of AWS's own DMA example. Please refer to [their documentation](https://github.com/aws/aws-fpga/tree/master/hdk/cl/examples/cl_dram_dma) for non PipelineC questions.

# Build the example

Use these steps to run the example:
1. Update to the latest PipelineC code

    cd ~/src/project_data/PipelineC/;
    git pull;`

2. Run the AWS environment setup scripts
    cd $AWS_FPGA_REPO_DIR
    source hdk_setup.sh
    source sdk_setup.sh
    cd $HDK_DIR/cl/examples/cl_dram_dma
    export CL_DIR=$(pwd)

3. Run the PipelineC tool
    cd ~/src/project_data/PipelineC/;
    rm -r /home/centos/pipelinec_syn_output; 
    python -u ./src/main.py 2>&1 | tee out.log`
