## 时间选择器
   一款时间选择器，同时支持时间单选与时间区域选择。整个实现以2D绘制完成，运用三角函数、3D旋转等技术。
## 属性
        <attr name="hour_redius" format="dimension|reference"/>     //小时时间半径
        <attr name="progress_radius" format="dimension|reference"/>  //小时时间进度半径
        <attr name="minute_radius" format="dimension|reference"/>    //分钟时间半径
        <attr name="hour_color" format="color|reference"/>           //小时时间颜色
        <attr name="progress_background_color" format="color|reference"/>   //小时时间进度背景颜色
        <attr name="progress_color" format="color|reference"/>       //小时时间进度颜色
        <attr name="minute_color" format="color|reference"/>         //分钟颜色
        <attr name="text_color" format="color|reference"/>           //文字颜色
        <attr name="hour_stroke_size" format="dimension|reference"/>  //小时时间粗度
        <attr name="minute_stroke_size" format="dimension|reference"/>  //分钟时间粗度
        <attr name="background_stroke_size" format="dimension|reference"/>  //进度背景粗度
        <attr name="text_size" format="dimension|reference"/>           //文字大小
        <attr name="start_angle" format="integer|reference"/>           //开始角度
        <attr name="end_angle" format="integer|reference"/>             //结束角度，在picker_model 为TIME_PICKER 时无效
        <attr name="measure_offset" format="dimension|reference"/>
        <attr name="picker_model">                                     //时间选择模式
            <enum name="TIME_PICKER" value="1"/>           //时间单选择
            <enum name="RANGE_PICKER" value="2"/>          //时间区域选择
        </attr>

## 使用方式
   在Layout引用CircleTimePicker控件，设置响应属性
   1、<cn.wxq.timepicker.CircleTimePicker
        android:layout_width="300dp"
        android:layout_height="300dp"
        android:id="@+id/circle_time_picker"
        app:background_stroke_size="15dp"
        app:picker_model="RANGE_PICKER"
        app:hour_redius="48dp"/>
   
    2、添加时间回调接口
        mTimePicker.setOnTimePickerListner(new CircleTimePicker.OnTimePickerListener() {
           @Override
           public void onTime(int hour, int minute) {
               Log.d("Tag", String.format("选择的时间%d : %d", hour, minute));
            }
        });
   
       或者：
        mTimePicker.setOnTimeRangePickerListener(new CircleTimePicker.OnTimeRangePickerListener() {
           @Override
           public void onRangeTime(int startHour, int startMinute, int endHour, int endMinute) {
                Log.d("Tag", String.format("选择的时间%02d:%02d ---%02d:%02d", startHour, startMinute, endHour, 
                      endMinute));
           }
        });
       以上接口返回都是12小时制时间。
       
      

    

