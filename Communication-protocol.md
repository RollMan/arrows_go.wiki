- Host Sends  
  {  
    "current": _int_ ,  
    "total": _int_ ,  
    "tlimit": _int_ ,  
    "grabbed": _int_ ,  
    "food":[  
      {"x": _float_, "y": _float_},  
      {"x": _float_, "y": _float_},  
      ...  
      {"x": _float_, "y": _float_}  
    ]  
    "start": _int_ ,  
  }  
- Guest Sends  
  {"x": _float_ ,  
   "y": _float_ ,  
   "vx": _float_ ,  
   "vy": _float_ ,  
   "sx": _float_ ,  
   "sy": _float_ ,  
   "sz": _float_ ,  
   "rt": _float_  
  }  
-- vx, vy is not necessary just to draw