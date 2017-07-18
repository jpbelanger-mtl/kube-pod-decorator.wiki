# Path structure
This describes the path structure in consul for the  
* config/
  * kube-pod-decorator/
    * \<env>/
      * \<app name>/
        * config
        * files/
          * application.yaml
          * Some_other_file.conf
          * [...]
        * templates/
          * Application.yaml.tpl
          * [...]
      * \<another app>/
        * [...]