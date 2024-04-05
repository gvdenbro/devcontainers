FROM quay.io/jupyter/all-spark-notebook:spark-3.5.1

USER root
# Generally, Dev Container Features assume that the non-root user (in this case jovyan)
# is in a group with the same name (in this case jovyan). So we must first make that so.
RUN groupadd jovyan && usermod -g jovyan -a -G users jovyan
# this allows us to launch the master and worker scripts without a terminal (passwordless)
RUN adduser jovyan sudo
RUN echo '%jovyan ALL=(ALL) NOPASSWD:ALL' >> /etc/sudoers
# somehow the rkernel doesn't see Rscript or... i don't get it
RUN ln -s /opt/conda/bin/Rscript /usr/bin/Rscript

USER jovyan

RUN pip install ipykernel ipywidgets pandas numpy matplotlib seaborn scikit-learn pyspark==3.5.1
