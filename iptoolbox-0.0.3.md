<div align="center">
<br><br><br>



[![Repository](https://img.shields.io/badge/Repository-002147?style=for-the-badge&logo=github&logoColor=white&labelColor=36454f)][Repository]
[![pypi](https://img.shields.io/badge/pypi-package-4b8bbe?style=for-the-badge&logo=python&logoColor=004242&labelColor=ffd43b)][pypi]
[![Documentation](https://img.shields.io/badge/Documentation-458b00?style=for-the-badge&logo=Read%20the%20Docs&logoColor=36454f&labelColor=b0bf1a)][Documentation]
[![BugTracker](https://img.shields.io/badge/Bug%20Tracker-red?style=for-the-badge&logo=openbugbounty&logoColor=white&labelColor=cd3700)][BugTracker]

[Repository]:https://github.com/V70024/iptoolbox/tree/0.0.3/
[pypi]:https://pypi.org/project/iptoolbox/0.0.3/
[Documentation]:https://github.com/V70024/iptoolbox/wiki/iptoolbox-0.0.3/
[BugTracker]:https://github.com/V70024/iptoolbox/issues/


<br><br><br><br>

</div>

## install
```
python3 -m pip install iptoolbox==0.0.3
```

## Features 
- `RandomIp4` class is for creating random IP
- `validation.ip4` Checks the correctness of the IP version 4 structural template
- `validation.ip6` Checks the correctness of the IP version 6 structural template

----

- ### class `iptoolbox.RandomIp4()`
    > `iptoolbox.RandomIp4(country_code: set = "ALL", random_seed=None)`

    RandomIp4 class is for creating random IP
    <br>


    - Parameters:
        - `country_code` (`set`, optional): - Enter the country code or you can enter `ALL` instead of the country code. In this case, the generated IP can be for any country . Defaults to `ALL`.
        - `random_seed` (`str` or `int`, optional): - used to initialize the random ip generator . Defaults to None.
    - Returns 
        - type: None

    <br><br>
    - ### methods
        - #### method `generate_ip()`
        
            Use `generate_ip` to generate an IP. It will return the created IP to you and add it to the `ip_list` list


            * Returns:
                * `str`: ip v4

        <br><br>



        - #### Examples:


            - simple :
                ```
                >>> import iptoolbox
                >>> iptoolbox.RandomIp4().generate_ip()
                '213.248.92.166'
                >>> 
                ```

                ```
                import iptoolbox
                r = iptoolbox.RandomIp4()
                print(r.generate_ip())
                print(r.ip_list)
                ```
                `139.81.25.43`

                `['139.81.25.43']`
                
            - using with :
                ```
                import iptoolbox
                with iptoolbox.RandomIp4(country_code="IR") as r:
                    print(r.generate_ip())
                ```
                `185.8.173.203`


            - using a for loop :
                ```
                import iptoolbox
                with iptoolbox.RandomIp4(country_code="US") as r:
                    for _ in range(10): 
                        r.generate_ip()
                    print(r.ip_list)
                ```
                `['205.252.16.87', '50.0.53.6', '154.26.1.61', '149.14.14.36', '130.244.138.15', '151.139.41.225', '200.186.105.44', '220.158.255.80', '199.180.221.10', '69.172.213.166']`


            - using seed :
                ```
                import iptoolbox
                with iptoolbox.RandomIp4(country_code="US", random_seed=24) as r:
                    for _ in range(10): 
                        r.generate_ip()
                    print(r.ip_list)
                ```
                `['204.246.205.39', '216.250.193.77', '63.218.150.66', '63.110.213.250', '63.146.54.87', '199.189.209.223', '204.98.216.96', '213.151.35.145', '206.71.103.208', '130.244.2.49']`












****








- ### Module `iptoolbox.validation`
    > `iptoolbox.validation.<?>`

    A set of tools for validation

    - ### functions


        - #### function `ip4()`
            > `iptoolbox.validation.ip4(ip:str)`
            
            Checks the correctness of the IP version 4 structural template

            - Parameters:
                - ip (`str`): enter ip version 4

            - Returns 
                - `bool`: If the entered IP has a correct pattern, it will return `True` for you, otherwise it will return `False`
        - #### Examples:
            - simple :
                ```
                >>> from iptoolbox import validation
                >>> validation.ip4("127.0.0.1")
                True
                >>> validation.ip4("127.0.0.256")
                False
                >>> validation.ip4("127.0.0.01")
                False
                >>> 
                ```

        - #### function `ip6()`
            > `iptoolbox.validation.ip6(ip:str)`
            
            Checks the correctness of the IP version 6 structural template

            - Parameters:
                - ip (`str`): enter ip version 6

            - Returns 
                - `bool`: If the entered IP has a correct pattern, it will return `True` for you, otherwise it will return `False`
        - #### Examples:
            - simple :
                ```
                >>> from iptoolbox import validation
                >>> validation.ip6("2001:db8:3333:4444:5555:6666:7777:8888")
                True
                >>> validation.ip6("2001:db8:3333:4444:CCCC:DDDD:EEEE:FFFF")
                True
                >>> validation.ip6("2001:db8:3333:4444:CCCC:DDDD:EEEE:ZZZZ")
                False
                >>> validation.ip6("192:168:100:100")
                False
                >>> 

                ```
        <br><br>

